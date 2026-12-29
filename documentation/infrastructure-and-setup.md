# Infrastructure and Setup

## 1. Overview

Infrastructure setup is the initial phase of the E-Commerce DevOps project. It involves preparing the cloud environment, configuring access permissions, setting up compute resources, and installing the tools required for application containerization, infrastructure automation, and Kubernetes deployment.

The main objective of this phase is to establish a suitable environment for implementing the DevOps workflow.

## 2. Infrastructure Components

### 2.1 AWS Account Creation

Amazon Web Services (AWS) is a cloud computing platform that provides various infrastructure services for hosting, managing, and deploying applications.

**Objectives:**
- Create an AWS account.
- Access the AWS Management Console.
- Understand the available AWS services.
- Prepare the account for infrastructure configuration.

**Setup Procedure:**
1. Visit https://aws.amazon.com/.
2. Select Create an AWS Account.
3. Enter the required account information.
4. Complete email and phone verification.
5. Complete the registration process.
6. Sign in to the AWS Management Console.

**Expected Outcome:** An AWS account is created and the AWS Management Console is accessible.

### 2.2 IAM User Creation

AWS Identity and Access Management (IAM) is used to securely manage access to AWS resources.

It allows administrators to create users, roles, and groups and assign permissions according to project requirements.

**Objectives:**
- Create an IAM user.
- Configure appropriate permissions.
- Understand AWS access management.
- Implement security best practices.

**Setup Procedure:**
1. Open the AWS Management Console.
2. Navigate to the IAM service.
3. Select Users.
4. Choose Create User.
5. Enter the required username.
6. Configure the required access options.
7. Assign appropriate permissions.
8. Review and create the user.
9. Configure MFA and credentials where applicable.

**Security Best Practices:**
- Follow the principle of least privilege.
- Enable Multi-Factor Authentication (MFA).
- Avoid sharing access credentials.
- Never upload AWS secret keys to GitHub.
- Rotate credentials when required.

**Expected Outcome:** An IAM user is configured with the required permissions.

### 2.3 EC2 Instance Creation

Amazon Elastic Compute Cloud (EC2) provides scalable virtual computing resources in the AWS cloud.

An EC2 instance acts as a virtual server that can be used to host applications and execute DevOps operations.

**Objectives:**
- Understand Amazon EC2.
- Launch a virtual server.
- Configure network settings.
- Establish secure SSH connectivity.

**Setup Procedure:**
1. Open the AWS Management Console.
2. Navigate to EC2.
3. Select Launch Instance.
4. Enter an instance name.
5. Select an appropriate Amazon Machine Image (AMI).
6. Choose an instance type.
7. Configure a key pair.
8. Configure the security group.
9. Review the settings.
10. Launch the instance.
11. Connect using SSH.

**Security Group Configuration:**
- SSH – Port 22: Restrict access to trusted IP addresses.
- HTTP – Port 80: Allow when required.
- HTTPS – Port 443: Allow when required.

**Expected Outcome:** An EC2 instance is provisioned and accessible through SSH.

### 2.4 Docker Installation

Docker is a containerization platform that packages applications and their dependencies into portable containers.

In this project, Docker is used to containerize the E-Commerce application and its microservices.

**Objectives:**
- Install Docker Engine.
- Understand containerization.
- Verify Docker installation.
- Execute basic Docker commands.

**Setup Procedure:**
1. Update the system packages.
2. Install the required dependencies.
3. Configure the official Docker repository.
4. Install Docker Engine and Docker CLI.
5. Start and enable the Docker service.
6. Verify the installation.

**Verification Commands:**

Check Docker version:

```bash
docker --version
```

Check Docker service:

```bash
sudo systemctl status docker
```

Run a test container:

```bash
sudo docker run hello-world
```

List running containers:

```bash
docker ps
```

List Docker images:

```bash
docker images
```

**Important Docker Concepts:**
- Image: A template used to create containers.
- Container: A running instance of an image.
- Dockerfile: Contains instructions for building Docker images.
- Docker Hub: A registry for storing and sharing images.
- Docker Compose: Defines and manages multi-container applications.

**Expected Outcome:** Docker is installed and ready to build and run containerized application services.

### 2.5 kubectl Installation

kubectl is the Kubernetes command-line interface used to communicate with Kubernetes clusters.

It allows users to deploy applications, inspect resources, and manage Kubernetes workloads.

**Objectives:**
- Install kubectl.
- Verify the installation.
- Understand basic Kubernetes management commands.

**Setup Procedure:**
1. Download the appropriate kubectl release.
2. Install the kubectl binary.
3. Configure the required permissions.
4. Move the binary to a directory included in the system PATH.
5. Verify the installation.

**Verification Commands:**

Check kubectl version:

```bash
kubectl version --client
```

Check cluster information:

```bash
kubectl cluster-info
```

List Kubernetes nodes:

```bash
kubectl get nodes
```

List pods:

```bash
kubectl get pods
```

List deployments:

```bash
kubectl get deployments
```

List services:

```bash
kubectl get services
```

**Important Kubernetes Concepts:**
- Pod: The smallest deployable unit in Kubernetes.
- Deployment: Manages application replicas and updates.
- Service: Exposes applications running inside a cluster.
- Namespace: Provides logical separation of resources.
- ConfigMap: Stores non-sensitive configuration data.
- Secret: Stores sensitive configuration data.

**Expected Outcome:** kubectl is installed and ready to communicate with a configured Kubernetes cluster.

### 2.6 Terraform Installation

Terraform is an Infrastructure as Code (IaC) tool developed by HashiCorp.

It allows infrastructure to be defined and managed through configuration files instead of manually creating resources.

In this project, Terraform is used for infrastructure automation and provisioning.

**Objectives:**
- Install Terraform.
- Understand Infrastructure as Code.
- Verify the installation.
- Learn basic Terraform commands.

**Setup Procedure:**
1. Configure the official HashiCorp package repository.
2. Update the system package information.
3. Install Terraform.
4. Verify the installation.
5. Create a working directory for Terraform configuration files.

**Verification Commands:**

Check Terraform version:

```bash
terraform --version
```

Initialize Terraform:

```bash
terraform init
```

Format configuration files:

```bash
terraform fmt
```

Validate configuration:

```bash
terraform validate
```

Preview infrastructure changes:

```bash
terraform plan
```

Apply infrastructure changes:

```bash
terraform apply
```

Destroy managed infrastructure:

```bash
terraform destroy
```

**Important Terraform Concepts:**
- Provider: Connects Terraform to infrastructure platforms.
- Resource: Represents an infrastructure component.
- Variable: Defines configurable input values.
- Output: Displays useful information after execution.
- State File: Tracks managed infrastructure.
- Module: A reusable collection of Terraform configurations.

**Expected Outcome:** Terraform is installed and ready to manage infrastructure using declarative configuration files.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| AWS | Cloud infrastructure |
| IAM | Identity and access management |
| EC2 | Virtual computing |
| Docker | Application containerization |
| kubectl | Kubernetes cluster management |
| Terraform | Infrastructure as Code |
| Linux | Operating environment |
| Git and GitHub | Version control and source management |

## 4. Infrastructure Workflow

The infrastructure setup follows this sequence:

1. AWS account creation.
2. IAM user configuration.
3. EC2 instance provisioning.
4. Docker installation.
5. kubectl installation.
6. Terraform installation.

## 5. Expected Results

After completing this phase:

- Cloud account and access configuration are prepared.
- Compute infrastructure is available where required.
- Docker is ready for containerization.
- kubectl is ready for Kubernetes management.
- Terraform is ready for infrastructure automation.
- The environment is prepared for subsequent DevOps implementation.

## 6. Security and Cost Considerations

- Use IAM permissions according to the principle of least privilege.
- Enable MFA for AWS accounts.
- Never commit passwords, private keys, or secret access keys to GitHub.
- Restrict SSH access.
- Avoid exposing unnecessary network ports.
- Monitor AWS resource usage and billing.
- Verify resource pricing before provisioning infrastructure.
- Clean up unused resources.

**Note:** AWS services may incur charges depending on resource types and usage. Check current pricing before provisioning. Installing tools locally does not require creating paid AWS resources.

## 7. References

- AWS Documentation: https://docs.aws.amazon.com/
- AWS IAM: https://docs.aws.amazon.com/iam/
- Amazon EC2: https://docs.aws.amazon.com/ec2/
- Docker Documentation: https://docs.docker.com/
- Kubernetes Documentation: https://kubernetes.io/docs/
- Terraform Documentation: https://developer.hashicorp.com/terraform/docs