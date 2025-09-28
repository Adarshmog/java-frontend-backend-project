# Frontend Dockerfile
FROM openjdk:8
WORKDIR /app
COPY target/frontend-1.0-RELEASE.jar frontend.jar
CMD java -Dserver.port=$PORT -jar frontend.jar

