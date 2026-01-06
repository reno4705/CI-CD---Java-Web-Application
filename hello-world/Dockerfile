FROM maven:3.8.6-jdk-11 AS build
WORKDIR /app
COPY pom.xml .
COPY server/pom.xml ./server/
COPY webapp/pom.xml ./webapp/
RUN mvn dependency:go-offline -B

# Copy source code
COPY . .

# Build the application
RUN mvn clean package -DskipTests

# Use Tomcat image for runtime
FROM tomcat:9.0-jdk11

# Remove default apps
RUN rm -rf /usr/local/tomcat/webapps/*

# Copy the WAR file from the build stage
COPY --from=build /app/webapp/target/*.war /usr/local/tomcat/webapps/ROOT.war

# Expose port 8080
EXPOSE 8080

# Start Tomcat
CMD ["catalina.sh", "run"]
