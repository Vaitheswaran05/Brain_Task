Project Overview

This project demonstrates an end-to-end DevOps CI/CD pipeline for deploying a frontend web application using AWS cloud services and Kubernetes. The application is containerized with Docker, stored in Amazon ECR, deployed on Amazon EKS, built using AWS CodeBuild, and monitored using AWS CloudWatch.

This project fulfills the requirements of containerization, CI/CD automation, Kubernetes deployment, cloud-native monitoring, and version control.

⸻

Technology Stack

Version Control: GitHub
Containerization: Docker
Container Registry: Amazon ECR
Orchestration: Kubernetes (Amazon EKS)
CI Tool: AWS CodeBuild
Monitoring: AWS CloudWatch
Cloud Provider: AWS (ap-south-1)

⸻

Project Structure

Brain-Tasks-App
├── dist/
├── Dockerfile
├── buildspec.yml
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
├── README.md

⸻

Step 1: Clone Application Repository

The application repository was cloned from GitHub and used as the base source code.

⸻

Step 2: Dockerization

The application was dockerized using an NGINX-based Docker image.
The application runs on port 3000 inside the container.

Docker image was tested locally to confirm application functionality.

⸻

Step 3: Amazon ECR Setup

An Amazon ECR repository named brain-tasks-app was created in the ap-south-1 region.

The Docker image was built and pushed to Amazon ECR using a multi-architecture build to ensure compatibility with EKS worker nodes.

ECR Image Repository:
675845727183.dkr.ecr.ap-south-1.amazonaws.com/brain-tasks-app

⸻

Step 4: Kubernetes (Amazon EKS)

An Amazon EKS cluster named brain-tasks-cluster was created using eksctl.

A managed node group (brain-nodes) was configured and successfully provisioned.

kubectl was configured to access the cluster, and node readiness was verified.

⸻

Step 5: Kubernetes Deployment and Service

The application was deployed to EKS using Kubernetes manifests.
	•	Deployment creates application pods using the ECR image
	•	Service exposes the application using a LoadBalancer

Namespace used: brain

⸻

Step 6: Continuous Integration with AWS CodeBuild

An AWS CodeBuild project was created and connected to the GitHub repository.

The build process performs the following:
	•	Authenticates to Amazon ECR
	•	Builds Docker image
	•	Tags image
	•	Pushes image to Amazon ECR

Build instructions are defined in buildspec.yml.

CodeBuild execution completed successfully.

⸻

Step 7: Application Deployment Verification

The application pods are running successfully in the EKS cluster.

Service type: LoadBalancer
The application is accessible through the AWS LoadBalancer DNS.

LoadBalancer ARN / DNS:
a1c336a7a50634d448bd4037c729e981-595876603.ap-south-1.elb.amazonaws.com

⸻

Step 8: Monitoring (CloudWatch)

CloudWatch is used for monitoring and logging.

Monitoring implemented:
	•	AWS CodeBuild build logs stored in CloudWatch Logs
	•	Build execution status tracked
	•	Kubernetes health verified using kubectl
	•	Application availability verified using LoadBalancer endpoint

⸻

Verification Commands Used

kubectl get nodes
kubectl get pods -n brain
kubectl get svc -n brain

⸻


Included in Repository:
	•	Dockerfile
	•	buildspec.yml
	•	Kubernetes YAML files
	•	README documentation
	•	Screenshots of build, deployment, and monitoring


⸻

Conclusion

This project successfully demonstrates a complete DevOps CI/CD workflow using AWS services and Kubernetes, covering containerization, automated builds, cloud deployment, and monitoring.

