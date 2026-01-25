***This project implements a 3-tier application architecture with an automated CI/CD pipeline using Jenkins and SonarQube deployed on separate AWS EC2 instances. Jenkins is used for continuous integration, including source code checkout, build, security scanning, and Docker image creation, while SonarQube performs static code analysis and enforces quality gates. The application is containerized using Docker, and the generated images are securely stored in JFrog Artifactory. Deployment is handled using Docker Compose, which pulls the required images from JFrog and runs the frontend and backend services as separate containers. This setup demonstrates a real-world DevOps workflow with proper tool segregation, artifact management, and automated deployment practices.


***<img width="1892" height="503" alt="image" src="https://github.com/user-attachments/assets/244ddc69-f9a2-44e6-91e5-cb2327ae621c" />

The above Jenkins pipeline visualization shows the complete CI/CD workflow execution for the 3-tier application. The pipeline begins with tool initialization and source code checkout from GitHub, followed by separate frontend and backend compilation stages to validate application code. Security checks are integrated early in the pipeline using GitLeaks to detect exposed secrets and SonarQube analysis to enforce code quality standards through a quality gate check. A Trivy filesystem scan is performed to identify potential vulnerabilities before containerization.

Once all quality and security checks pass, Docker images for both frontend and backend services are built and authenticated against JFrog Artifactory. The images are then pushed to the JFrog Docker repository for centralized storage and versioning. The stage-wise execution view clearly highlights successful and failed runs, providing visibility into pipeline performance, execution time, and failure points. This structured pipeline ensures secure, reliable, and repeatable application builds aligned with real-world DevOps practices.


***

<img width="1891" height="483" alt="image" src="https://github.com/user-attachments/assets/dcc9c78e-f7cc-46b0-b412-5205a576c5ae" />
The above screenshot shows the SonarQube webhook configuration used to integrate SonarQube with the Jenkins CI/CD pipeline. The webhook is configured to notify Jenkins automatically once the code analysis is completed by SonarQube. After each analysis, SonarQube sends an HTTP POST request with the quality gate result to the Jenkins webhook endpoint, enabling Jenkins to make real-time decisions on whether the pipeline should continue or fail. This integration ensures that quality gate checks are enforced automatically, eliminating manual intervention and improving the reliability of the CI/CD process.

