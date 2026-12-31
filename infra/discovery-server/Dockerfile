FROM maven:3.9.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY . .
RUN mvn clean package -pl infra/discovery-server -am -DskipTests
EXPOSE 8761
ENTRYPOINT ["sh", "-c", "exec java -jar /app/infra/discovery-server/target/discovery-server-*.jar"]
