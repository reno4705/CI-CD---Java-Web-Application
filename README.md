# Java Web App CI/CD with GitHub Actions, Docker, and AWS EC2

This project demonstrates a complete CI/CD pipeline for a Java-based web application. The pipeline uses GitHub Actions to automatically build, containerize with Docker, and deploy the application to an AWS EC2 instance.

![CI/CD Workflow](https://imgur.com/Hk28ffE.png)

## 🚀 Project Overview

The core of this project is to automate the deployment process, ensuring that any changes pushed to the repository are quickly and reliably deployed to the server.

-   **Continuous Integration (CI)**: On every push to the `main` branch, the GitHub Actions workflow is triggered. It checks out the code, sets up the Java environment, and builds the application using Maven.
-   **Dockerization**: After a successful build, the workflow builds a Docker image containing the Java application. This image is then pushed to GitHub Container Registry (ghcr.io).
-   **Continuous Deployment (CD)**: The final stage involves securely connecting to a pre-configured AWS EC2 instance, pulling the latest Docker image from the registry, and running it as a container.

## 🛠️ Technology Stack

-   **Application**: Java Web Application
-   **Build Tool**: Apache Maven
-   **CI/CD**: GitHub Actions
-   **Containerization**: Docker
-   **Cloud Provider**: Amazon Web Services (AWS)
-   **Deployment Target**: AWS EC2 Instance
-   **Container Registry**: GitHub Container Registry (ghcr.io)

## ⚙️ Workflow Configuration

The entire CI/CD process is defined in the `.github/workflows/docker-build-push.yml` file. Here's a breakdown of the key steps:

1.  **Checkout Repository**: The workflow begins by checking out the source code.
2.  **Set up JDK**: It sets up the required Java Development Kit (JDK) version.
3.  **Build with Maven**: The application is compiled and packaged into a `.war` file using `mvn -B package --file pom.xml`.
4.  **Log in to Registry**: Authenticates with GitHub Container Registry using a `GITHUB_TOKEN`.
5.  **Build and Push Docker Image**: A Docker image is built using the provided `Dockerfile` and pushed to `ghcr.io`.
6.  **Deploy to EC2**:
    -   Uses `appleboy/ssh-action` to securely connect to the EC2 instance.
    -   Pulls the latest Docker image from the registry.
    -   Stops and removes any existing container to prevent conflicts.
    -   Runs the new Docker image as a container, mapping the necessary ports.

## 📋 Prerequisites

To run this project, you will need:

-   An **AWS Account** with a configured EC2 instance.
-   A **GitHub Account**.
-   **Docker** installed on your local machine for testing and on the EC2 instance.
-   **Java** and **Maven** installed locally for development.

### AWS EC2 Setup

1.  Launch a new EC2 instance (e.g., `t2.micro` with Amazon Linux 2).
2.  Install Docker on the instance.
3.  Ensure the EC2 instance's security group allows inbound traffic on the port your application will use (e.g., port 8080).

### GitHub Secrets

You must configure the following secrets in your GitHub repository settings (`Settings > Secrets and variables > Actions`):

-   `EC2_HOST`: The public IP address or DNS name of your EC2 instance.
-   `EC2_USER`: The username for logging into your EC2 instance (e.g., `ec2-user`).
-   `EC2_SSH_KEY`: The private SSH key used to connect to your EC2 instance.

## 🚀 How to Use

1.  **Fork this repository.**
2.  **Set up your AWS EC2 instance** and configure the required GitHub secrets as described above.
3.  **Push a commit** to the `main` branch or manually trigger the workflow from the Actions tab.
4.  The GitHub Actions pipeline will automatically build, push, and deploy the application.
5.  Access your deployed application at `http://<your-ec2-host>:8080/hello-world`.

---

## ⭐ Support the Project

If you found this helpful, consider **starring** ⭐ the repository and sharing it with your network! 🚀
