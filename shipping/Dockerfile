FROM maven:3.10.2-eclipse-temurin-25 AS builder
WORKDIR /app
COPY ./shipping-v4/pom.xml ./
COPY ./shipping-v4/src ./src
RUN mvn clean package
RUN mv target/shipping.jar shipping.jar

FROM eclipse-temurin:25-jre-alpine
WORKDIR /app
EXPOSE 8080

# Create non-root user and set directory permissions
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop && \
    chown -R roboshop:roboshop /app

# Copy and rename the JAR with proper ownership in one step
COPY --from=builder --chown=roboshop:roboshop /app/target/shipping.jar shipping.jar

USER roboshop
CMD ["java", "-jar", "shipping.jar"]


# FROM maven:3.10.2-eclipse-temurin-25
# WORKDIR /app
# EXPOSE 8080
# COPY ./shipping-v4/pom.xml ./
# COPY ./shipping-v4/src ./src
# RUN mvn clean package
# RUN mv target/shipping.jar shipping.jar
# CMD ["java", "-jar", "shipping.jar"]

