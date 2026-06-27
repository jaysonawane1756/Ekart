# EKart — 3-Tier CI/CD Project

Spring Boot (Controller → Service → Repository) + MySQL, built and deployed through an
11-stage Jenkins pipeline to AWS EKS.

```
Browser/Client
      ↓
Controller (ProductController) — Presentation tier
      ↓
Service (ProductService) — Business logic tier
      ↓
Repository (ProductRepository, Spring Data JPA) — Data access tier
      ↓
MySQL (mysql-deployment in k8s)
```

## Project layout

```
ekart-project/
├── pom.xml
├── Jenkinsfile
├── docker/
│   └── Dockerfile
├── k8s/
│   └── deploymentservice.yml
└── src/
    ├── main/java/com/ekart/app/
    │   ├── EkartApplication.java
    │   ├── controller/ProductController.java
    │   ├── service/ProductService.java
    │   ├── repository/ProductRepository.java
    │   └── model/Product.java
    └── test/java/com/ekart/app/ProductServiceTest.java
```

## What each stage does, and what it needs from you

| # | Stage | What it needs set up beforehand |
|---|-------|----------------------------------|
| 1 | Git Checkout | Repo URL in Jenkinsfile pointed at your GitHub remote |
| 2 | Compile | Maven (`maven3`) + JDK 17 (`jdk-17`) configured in **Manage Jenkins → Tools** |
| 3 | Unit Tests | Nothing extra — uses H2 in-memory DB, no real MySQL needed at this stage |
| 4 | SonarQube Analysis | SonarQube server running + configured in **Manage Jenkins → System** as `sonar-scanner`; token saved as Jenkins credential |
| 5 | OWASP Dependency Check | OWASP Dependency-Check plugin installed in Jenkins, tool name `DC`; NVD API key saved as a **Secret text** credential with ID `nvd-api-key` |
| 6 | Build | Just needs steps 2–5 to pass |
| 7 | Deploy to Nexus | Nexus server running; Maven settings configured via **Config File Provider** plugin with ID `global-maven`; repo URLs in `pom.xml`'s `<distributionManagement>` updated to your Nexus IP |
| 8 | Build & Tag Docker Image | Docker installed on the Jenkins agent; Jenkins user added to the `docker` group |
| 9 | Push to Docker Hub | Docker Hub password saved as **Secret text** credential with ID `dockerhub-pwd`. Currently set to Docker Hub username `jaysonawane1756` — confirm this matches your actual Docker Hub account |
| 10 | EKS & Kubectl Config | `aws-cli` and `kubectl` installed on the Jenkins agent; an IAM role/user with EKS access attached (instance profile if Jenkins runs on EC2); EKS cluster named `project-cluster` already created in `ap-south-1` |
| 11 | Deploy to K8s | `k8s/deploymentservice.yml` present in the repo at that path |

## Before you run this for real

1. **Confirm Docker Hub username** — the project is set to `jaysonawane1756` for the Git repo,
   Docker image tags, and Docker Hub login. If your actual Docker Hub account uses a
   different username than your GitHub one, update it in `Jenkinsfile` (3 spots) and
   `k8s/deploymentservice.yml` (1 spot).
2. **`pom.xml` → `<distributionManagement>`** — replace `<NEXUS_SERVER_IP>` with your Nexus
   server's actual IP or hostname.
3. **Jenkins credentials to create** (Manage Jenkins → Credentials):
   - `nvd-api-key` (Secret text) — get a free key at https://nvd.nist.gov/developers/request-an-api-key
   - `dockerhub-pwd` (Secret text) — your Docker Hub password or access token
   - AWS credentials — either an IAM instance profile on the Jenkins EC2 box, or an
     `aws-credentials` binding if Jenkins runs elsewhere
4. **EKS cluster** — create it ahead of time with `eksctl` or Terraform; the pipeline only
   configures kubectl against it, it doesn't create the cluster.
5. **MySQL password** — the placeholder `root123` in `k8s/deploymentservice.yml`'s Secret is
   for demo purposes only; change it before any real deployment.

## Running locally without Jenkins (sanity check)

```bash
# Build
mvn clean package

# Run with local MySQL (or override DB_HOST/DB_USER/DB_PASSWORD env vars)
java -jar target/ekart-app.jar

# Test the API
curl http://localhost:8080/api/products/health
curl -X POST http://localhost:8080/api/products \
  -H "Content-Type: application/json" \
  -d '{"name":"Laptop","category":"Electronics","price":55000,"quantity":10}'
curl http://localhost:8080/api/products
```

## Building and testing the Docker image locally

```bash
docker build -t ekart:test -f docker/Dockerfile .
docker run -p 8080:8080 \
  -e DB_HOST=host.docker.internal \
  -e DB_USER=root -e DB_PASSWORD=root \
  ekart:test
```

## Deploying to k8s manually (to test before wiring up Jenkins)

```bash
aws eks update-kubeconfig --region ap-south-1 --name project-cluster
kubectl apply -f k8s/deploymentservice.yml
kubectl get pods
kubectl get svc ekart-service   # grab the LoadBalancer external IP once it's assigned
```
