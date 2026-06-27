# ---- Stage 1: Build ----
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests=true

# ---- Stage 2: Runtime ----
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

# Run as non-root for security (also helps OWASP/SonarQube findings)
RUN addgroup -S ekart && adduser -S ekart -G ekart

COPY --from=build /app/target/ekart-app.jar app.jar

RUN chown ekart:ekart app.jar
USER ekart

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
