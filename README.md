# Jenkins CI/CD Pipeline Project

## Project Overview

This project demonstrates the implementation of an automated Continuous Integration and Continuous Delivery (CI/CD) pipeline for a Java calculator application using Jenkins, Maven, Git, GitHub and JUnit.

The pipeline automates source code checkout, application compilation, unit testing, artifact packaging, artifact archiving and simulated application deployment.

Jenkins monitors the GitHub repository through SCM polling and automatically triggers the pipeline when new changes are detected.

## Project Objectives

- Configure and operate a Jenkins automation server.
- Integrate Jenkins with GitHub.
- Implement Pipeline as Code using a declarative Jenkinsfile.
- Automate Java application compilation and testing.
- Generate, archive and fingerprint JAR artifacts.
- Simulate application deployment and verify execution.
- Configure automatic build triggering through SCM polling.
- Apply repository hygiene and security best practices.
- Develop practical CI/CD troubleshooting skills.

## Technology Stack

| Technology | Purpose |
|---|---|
| Ubuntu 24.04 LTS (WSL2) | Linux development environment |
| Jenkins | CI/CD automation |
| OpenJDK 21 | Java development and execution |
| Apache Maven 3.8.7 | Build and dependency management |
| Git 2.43.0 | Version control |
| GitHub | Remote source code repository |
| JUnit 5 | Automated unit testing |
| Groovy | Declarative Jenkins pipeline |
| Bash | Command execution and deployment automation |

## CI/CD Architecture

```mermaid
flowchart TD
    A[Developer] --> B[Local Git Repository]
    B -->|Git Push| C[GitHub Repository]
    C -->|SCM Polling| D[Jenkins]
    D --> E[Checkout]
    E --> F[Build]
    F --> G[Test]
    G --> H[Package]
    H --> I[Archive and Fingerprint Artifact]
    I --> J[Simulated Deployment]
    J --> K[Application Execution and Checksum]
    G --> L[JUnit Test Reports]
```

## Repository Structure

```text
jenkins-cicd-project/
├── .gitignore
├── Jenkinsfile
├── README.md
├── pom.xml
└── src/
    ├── main/
    │   └── java/com/example/
    │       └── Calculator.java
    └── test/
        └── java/com/example/
            └── CalculatorTest.java
```

## Application Features

The Java calculator application implements:

- Addition
- Subtraction
- Multiplication
- Division
- Division-by-zero exception handling

## Pipeline Stages

| Stage | Description |
|---|---|
| Checkout | Retrieves source code from GitHub. |
| Build | Compiles the Java application using Maven. |
| Test | Executes JUnit tests and publishes test reports. |
| Package | Generates a JAR artifact and archives it with fingerprinting enabled. |
| Deploy | Copies the JAR into a deployment directory, executes the application and generates a SHA-256 checksum. |

The pipeline also implements timestamps, concurrent build prevention and post-execution success and failure messages.

## Running the Application Locally

### Prerequisites

- Java 21
- Maven
- Git

### Clone the Repository

```bash
git clone https://github.com/NANA-2016/jenkins-cicd-project.git
cd jenkins-cicd-project
```

### Compile the Application

```bash
mvn clean compile
```

### Run Automated Tests

```bash
mvn test
```

### Package the Application

```bash
mvn package
```

### Execute the Application

```bash
java -cp target/jenkins-cicd-project-1.0.0.jar com.example.Calculator
```

Expected output:

```text
Jenkins CI/CD Calculator
Addition: 15
Subtraction: 5
Multiplication: 50
Division: 2
```

## Jenkins Configuration

The Jenkins pipeline is configured using the following settings:

| Setting | Configuration |
|---|---|
| Pipeline name | jenkins-cicd-pipeline |
| Definition | Pipeline script from SCM |
| SCM | Git |
| Branch | */main |
| Script path | Jenkinsfile |
| Lightweight checkout | Enabled |
| Build trigger | Poll SCM |
| Polling schedule | H/5 * * * * |

The Jenkins JDK and Maven tool installation names must match those declared in the Jenkinsfile.

## Automated Build Triggering

Jenkins is configured to poll the GitHub repository approximately every five minutes.

When a new commit is detected on the main branch, Jenkins automatically initiates a pipeline build.

Automatic triggering was successfully verified through build #4, which recorded the following build cause:

```text
Started by an SCM change
```

The build completed successfully without manual intervention.

## Automated Testing

JUnit is used to validate application functionality and exception handling.

| Test Case | Result |
|---|---|
| Addition | Passed |
| Subtraction | Passed |
| Multiplication | Passed |
| Division | Passed |
| Division by zero | Passed |

Verified test results:

- Total tests: 5
- Passed: 5
- Failed: 0
- Skipped: 0
- Pass rate: 100%

Jenkins publishes the Maven Surefire test reports for visibility and build validation.

## Artifact Management

The pipeline generates the following artifact:

```text
jenkins-cicd-project-1.0.0.jar
```

Jenkins archives the generated JAR and records its fingerprint to support artifact traceability.

The deployment stage also generates a SHA-256 checksum for the deployed artifact.

## Simulated Deployment

The deployment stage performs the following operations:

1. Creates a local deployment directory.
2. Copies the packaged JAR into the directory.
3. Executes the Java calculator application.
4. Generates a SHA-256 checksum.
5. Reports pipeline completion.

This deployment is a local simulation within the Jenkins workspace rather than a production infrastructure deployment.

## Security and Repository Hygiene

The project applies the following practices:

- Exclusion of generated build and deployment artifacts.
- Exclusion of common sensitive files and credential files.
- Exclusion of IDE configuration and operating system files.
- Review of Git changes before staging and committing.
- Prevention of concurrent pipeline executions.
- Avoidance of hardcoded credentials in the Jenkinsfile.

GitHub SCM checkout is configured to use a fine-grained personal access token stored securely in Jenkins Credentials Manager.

The credential management implementation includes:

- Repository-specific token configuration.
- Read-only Contents and Metadata permissions.
- Time-limited token expiration.
- Secure credential storage in Jenkins.
- Credential references instead of hardcoded secrets.
- Git credential handling through GIT_ASKPASS.
- Successful pipeline execution with the configured credential.

The repository remains public. Jenkins credential integration was verified through console output and successful pipeline execution.

## Troubleshooting and Lessons Learned

During implementation, several practical troubleshooting activities were performed:

- Correcting Jenkins pipeline SCM configuration.
- Configuring the correct Git branch.
- Investigating Jenkins Git installation warnings.
- Verifying Git executable availability under the Jenkins service account.
- Diagnosing Linux filesystem permission restrictions.
- Comparing local and remote Git commit revisions.
- Validating SCM polling and automatic build triggering.
- Reviewing generated artifacts and repository exclusion rules.

These activities strengthened practical understanding of Jenkins administration, Git integration, Linux permissions and CI/CD diagnostics.

## Project Status

- [x] Java calculator application implemented
- [x] Maven build automation verified
- [x] All five JUnit tests passing
- [x] Declarative Jenkins pipeline implemented
- [x] JAR artifact packaging verified
- [x] Artifact archiving and fingerprinting verified
- [x] Simulated application deployment successful
- [x] Automatic SCM build triggering verified
- [x] Repository housekeeping completed
- [x] Jenkins credential management integration verified
- [ ] Portfolio evidence publication

## Future Improvements

- Implement automated credential rotation and expiration monitoring.
- Introduce GitHub webhook-based build triggering.
- Containerize the application using Docker.
- Integrate static code analysis.
- Implement vulnerability scanning.
- Introduce deployment to a dedicated staging environment.
- Configure build notifications.

## Author

Faith

This project was developed as a hands-on DevOps learning and portfolio project demonstrating practical CI/CD automation, source control, automated testing, artifact management and troubleshooting.
