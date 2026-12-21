FROM maven:3.10.2-eclipse-temurin-25
WORKDIR /app
EXPOSE 8080
COPY ./shipping-v4/pom.xml ./
COPY ./shipping-v4/src ./src
RUN mvn clean package
RUN mv target/shipping.jar shipping.jar
CMD ["java", "-jar", "shipping.jar"]

