# Backend Dockerfile
FROM openjdk:8
WORKDIR /app
COPY target/backend-1.0-RELEASE.jar backend.jar
CMD java -Dserver.port=$PORT -jar backend.jar

