FROM maven:3.9-eclipse-temurin-25 AS build

WORKDIR /workspace/api-management-service
COPY api-management-service/pom.xml ./pom.xml
RUN mvn -q dependency:go-offline

COPY api-management-service/src ./src
RUN mvn clean package -DskipTests

FROM eclipse-temurin:25-jre

WORKDIR /app
COPY --from=build /workspace/api-management-service/target/api-management-service-0.0.1-SNAPSHOT.jar app.jar

EXPOSE 8081
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
