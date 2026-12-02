# **1. Define Pod Lifecycle** 

A **Pod** is the smallest deployable unit in Kubernetes. The pod lifecycle describes the different phases a pod goes through from creation to termination. 

##### **Pod Phases** 

**1. Pending** 

   - Pod is accepted by Kubernetes but containers are not yet running. 

   - 

      - Reasons: 

      - Image is downloading 

      - Scheduler is finding a node 

      - PVC is not bound 

      - Insufficient CPU/memory 

**2. Running** 

   - Pod is assigned to a node. 

   - At least one container is running or starting. 

**3. Succeeded** `○` All containers completed successfully. 

**4. Failed** 

   - Containers terminated with failure. 

   - Exit code is non-zero. 

**5. Unknown** 

   - Kubernetes cannot determine pod state. 

   - Usually due to node communication issue. 

##### **Container States** 

rohaanverse devops questions set Page 1 

##### Inside a pod, containers can be: 

- **Waiting** 

- **Running** 

- **Terminated** 

Useful commands: 

kubectl get pods kubectl describe pod <pod-name> kubectl logs <pod-name> kubectl get events 

rohaanverse devops questions set Page 2 

# **2. Describe Kubernetes Architecture** 

Kubernetes architecture has two major parts: 

**1. Control Plane** 

**2. Worker Nodes** 

**Control Plane Components** 

##### **1. API Server** 

The API Server is the entry point for Kubernetes. Every command from kubectl, CI/CD tools, or external systems talks to the API Server. 

Example: 

kubectl get pods 

This request goes to the API Server. 

##### **2. etcd** 

etcd is a distributed key-value database that stores the complete cluster state. 

It stores: 

- 

   - Pods 

- Deployments 

- Services 

- Secrets 

- 

   - ConfigMaps 

- Cluster configuration 

##### **3. Scheduler** 

The scheduler decides on which worker node a pod should run. 

rohaanverse devops questions set Page 3 

##### It checks: 

- CPU and memory availability 

- Node selectors 

- Taints and tolerations 

- Affinity and anti-affinity rules 

##### **4. Controller Manager** 

Controller Manager ensures the desired state matches the actual state. 

Example: 

If a Deployment requires 3 replicas and one pod dies, the controller creates a new pod. 

##### **5. Cloud Controller Manager** 

Used in cloud environments like AWS, Azure, or GCP. It manages: 

- Load balancers 

- 

- 

   - Cloud volumes 

   - Node lifecycle 

- Route configuration 

##### **Worker Node Components** 

##### **1. kubelet** 

kubelet runs on every worker node. It communicates with the API Server and ensures containers are running as expected. 

##### **2. kube-proxy** 

kube-proxy manages networking rules and service communication inside the cluster. 

##### **3. Container Runtime** 

rohaanverse devops questions set Page 4 

Responsible for running containers. Examples: 

- containerd 

- CRI-O 

- Docker older setups 

rohaanverse devops questions set Page 5 

## 3. Difference Between Deployment and StatefulSet Deployment 

A Deployment is used for **stateless applications** . Where pods are identical and replaceable. If a pod goes down, k8s creates a new pod with different name. 

Examples: 

- Frontend applications 

- Backend APIs 

- Microservices 

Features: 

- Pods are interchangeable 

- Pod names are random 

- Easy scaling 

- Rolling updates supported 

- No stable network identity 

Example pod names: 

app-deployment-7d98f9c7b6-xz12a app-deployment-7d98f9c7b6-ab45c **StatefulSet** 

A StatefulSet is used for **stateful applications** . means application need fixed storage, fixed pod name, fixed identity. 

Examples: 

- MySQL 

- MongoDB 

rohaanverse devops questions set Page 6 

- Kafka 

- Elasticsearch 

- Cassandra 

Features: 

- Stable pod names 

- Stable network identity 

- Ordered deployment 

- Ordered termination 

- Persistent storage per pod 

Example pod names: 

mysql-0 mysql-1 mysql-2 **Interview Summary** 

“Deployment is used for stateless applications where pods are replaceable. StatefulSet is used for stateful applications where each pod needs stable identity, stable storage, and ordered startup or shutdown.” 

rohaanverse devops questions set Page 7 

# **4. Difference Between Persistent Volume and Persistent Volume Claim** 

**Persistent Volume** 

A **Persistent Volume** , or PV, is actual storage in the Kubernetes cluster. 

It can come from: 

- AWS EBS, Azure Disk, NFS, Local storage 

- GCP Persistent Disk 

PV is created by the admin or dynamically by a StorageClass. **Persistent Volume Claim** 

A **Persistent Volume Claim** , or PVC, is a request for storage made by a user or application. 

The application says: 

“I need 10 GB storage with ReadWriteOnce access.” Kubernetes then binds a suitable PV to that PVC. 

**Simple Example** 

PV = Actual storage 

PVC = Request for storage **Interview Answer** 

“PV is the physical or actual storage resource in Kubernetes, while PVC is a request made by the pod/application to consume that storage. Pods do not directly use PV; they use PVC.” 

rohaanverse devops questions set Page 8 

## **6. Which is Static and Which is Dynamic in PV and PVC?** 

##### **Static Provisioning** 

In static provisioning, the admin manually creates the PV first. Flow: 

Admin creates PV → User creates PVC → PVC binds to matching PV 

So, **PV is static** when manually created. 

**Dynamic Provisioning** 

In dynamic provisioning, Kubernetes automatically creates the PV when a PVC is created. 

Flow: 

User creates PVC → StorageClass provisions PV automatically Dynamic provisioning requires a **StorageClass** . 

**Interview Answer** 

“In static provisioning, the PV is created manually by the admin. In dynamic provisioning, the PVC triggers automatic PV creation using a StorageClass.” 

rohaanverse devops questions set Page 9 

## 7. Difference Between Ingress Controller and Load Balancer 

###### **Load Balancer** 

A Load Balancer exposes services externally. In AWS, if we create a Kubernetes service of type LoadBalancer, AWS creates an external load balancer. Example: 

type: LoadBalancer 

It usually works at Layer 4 or Layer 7 depending on configuration. 

###### **Ingress** 

Ingress provides HTTP/HTTPS routing rules. Example: 

example.com/api → api-service example.com/web → web-service 

###### **Ingress Controller** 

Ingress rules alone do nothing. We need an Ingress Controller like: 

- NGINX Ingress Controller 

- AWS ALB Ingress Controller 

- Traefik 

- HAProxy 

###### **Difference** 

“Load Balancer exposes one service externally, while Ingress allows routing multiple applications using host-based or path-based routing through a single external entry point.” 

rohaanverse devops questions set Page 10 

# **8. Difference Between git pull and git fetch** 

git fetch downloads changes from the remote repository but does not merge them into the current branch. git fetch origin 

It is safe because local code is not changed. **git pull** 

git pull downloads changes and merges them into the current branch. Internally: 

git pull = git fetch + git merge **Interview Answer** 

“git fetch only downloads remote changes and allows us to review them before merging. git pull downloads and immediately merges remote changes into the current branch.” 

rohaanverse devops questions set Page 11 

# 9. When Do We Use Snapshot Version and Release Version? 

This is common in Java/Maven projects. **Snapshot Version** 

A snapshot version is used during active development. Example: 

1.0.0-SNAPSHOT 

Meaning: 

- Code is still under development 

- Frequent changes are expected 

- Not production-ready 

- Used in dev/test environments 

##### **Release Version** 

A release version is stable and production-ready. Example: 

- 1.0.0 

Meaning: 

- Code is finalized 

- Tested 

- Immutable 

- Used for production deployments 

- **Interview Answer** 

“We use SNAPSHOT versions during development because they can change frequently. Release versions are fixed, stable, and used for production deployments.” 

rohaanverse devops questions set Page 12 

# **10. What is Terraform?** 

Terraform is an open-source **Infrastructure as Code** tool created by HashiCorp. 

It is used to create and manage cloud infrastructure using configuration files. 

Terraform supports many providers: 

- AWS 

- Azure 

- GCP 

- Kubernetes 

- VMware 

- GitHub 

##### **Terraform Benefits** 

- Infrastructure as Code 

- Version-controlled infrastructure 

- Repeatable deployments 

- Automation 

- Multi-cloud support 

- State management 

Example: 

resource "aws_instance" "web" { ami          = "ami-123456" instance_type = "t2.micro" 

} 

rohaanverse devops questions set Page 13 

# **11. What is a State File in Terraform?** 

Terraform state file stores information about infrastructure managed by Terraform. Default file: terraform.tfstate 

It maps Terraform configuration to real cloud resources. Example: 

Terraform code: resource "aws_instance" "web" {} State file stores: 

- EC2 instance ID, Region, Tags 

- Resource attributes, Dependencies 

- **Why State File is Important** Terraform uses state file to know: 

- What resources exist 

- What needs to be created 

- What needs to be updated 

- What needs to be deleted 

**Best Practice** 

For team environments, store state remotely using: 

- S3 backend 

- DynamoDB locking 

- Terraform Cloud 

- Azure Storage Account 

rohaanverse devops questions set Page 14 

## 12. How to Recover a Corrupted State File in Terraform? 

If Terraform state file is corrupted, we can recover using these methods: 

###### **1. Restore from Backup** 

Terraform automatically creates a backup file locally: terraform.tfstate.backup 

We can restore it: 

cp terraform.tfstate.backup terraform.tfstate 

###### **2. Restore from Remote Backend Versioning** 

If using S3 backend, enable versioning on the S3 bucket. Then restore previous state version from S3. 

###### **3. Use terraform state pull** 

If remote state is still valid: 

terraform state pull > terraform.tfstate 

###### **4. Import Existing Resources** 

If state is lost, import existing resources again: terraform import aws_instance.web i-1234567890abcdef 

###### **5. Avoid Direct Manual Editing** 

Manual editing should be the last option and must be done carefully. 

###### **Interview Answer** 

“To recover corrupted Terraform state, first restore from backup or remote backend versioning. If backup is not available, use terraform import to import existing infrastructure back into state. In production, remote backend with versioning and locking is the best practice.” 

rohaanverse devops questions set Page 15 

##### 13. Difference Between for_each and count in Terraform 

count is used when we need multiple similar resources. Example: 

resource "aws_instance" "web" { count        = 3 ami          = "ami-123456" instance_type = "t2.micro" 

} 

To a ccess:  aws_instance.web[0].id 

**for_each:** for_each is used when we need resources based on map or set values. Example: 

resource "aws_iam_user" "users" { for_each = toset(["dev", "qa", "prod"]) name    = each.key 

} 

Access: 

aws_iam_user.users["dev"].id 

###### **Main Difference** 

- count uses numeric index, for_each uses keys. 

- for_each is better when resources need unique names. 

**Interview Answer** 

“count is index-based and suitable for identical resources. for_each is key-based and better when creating multiple resources with unique names or configurations.” 

rohaanverse devops questions set Page 16 

# **14. Types of Modules in Terraform** 

Terraform modules are reusable Terraform configurations. **1. Root Module** 

The main directory where Terraform is executed. Example: main.tf, variables.tf, outputs.tf **2. Child Module** 

A module called from another module. Example: module "vpc" { source = "./modules/vpc" } 

##### **3. Local Module** 

Module stored locally in the same repository. Example: source = "./modules/ec2" 

##### **4. Remote Module** 

Module stored remotely. 

Sources can be: Terraform Registry, GitHub, Bitbucket, S3 Example: 

module "vpc" { source = "terraform-aws-modules/vpc/aws" } 

**Interview Answer** 

“Terraform modules are mainly root modules and child modules. Based on source, modules can be local modules or remote modules. Modules help us reuse code and maintain standard infrastructure patterns.” 

rohaanverse devops questions set Page 17 

## 15. What is a State File and How Do You Lock It? 

Terraform state file stores current infrastructure details. State locking prevents multiple users from modifying the same state file at the same time. 

**Why Locking is Needed** 

Without locking: 

- Two users may run Terraform simultaneously 

- State file may get corrupted 

- Infrastructure may become inconsistent 

**AWS State Locking** 

Common setup: 

- S3 bucket for remote state 

- DynamoDB table for state locking 

Backend example: 

terraform { 

backend "s3" { 

bucket        = "my-terraform-state-bucket" key           = "dev/terraform.tfstate" region        = "ap-south-1" dynamodb_table = "terraform-lock-table" } 

} 

###### **Interview Answer** 

“Terraform state file tracks infrastructure resources. We lock it using backend locking. In AWS, we usually store state in S3 and use DynamoDB for state locking to avoid concurrent modifications.” 

rohaanverse devops questions set Page 18 

## 16. What is Docker? 

Docker is a containerization platform used to package applications with all required dependencies. A Docker container includes: 

- Application code, Runtime, Libraries, Environment variables, Dependencies 

###### **Benefits** 

- Consistent environment 

- Faster deployment 

- Lightweight compared to virtual machines 

- Easy scaling 

- Works well with CI/CD and Kubernetes 

**Docker Components** 

**1. Dockerfile:** Instructions to build image 

**2. Docker Image:** Read-only template 

**3. Docker Container:** Running instance of image 

**4. Docker Registry:** Stores images Examples: Docker Hub, AWS ECR, Azure Container Registry 

rohaanverse devops questions set Page 19 

16.1 Write a Dockerfile for a Java Application Simple Java Spring Boot Dockerfile 

FROM eclipse-temurin:17-jre WORKDIR /app COPY target/myapp.jar app.jar EXPOSE 8080 ENTRYPOINT ["java", "-jar", "app.jar"] **Multi-stage Dockerfile** 

FROM maven:3.9-eclipse-temurin-17 AS build WORKDIR /app COPY pom.xml . COPY src ./src RUN mvn clean package -DskipTests FROM eclipse-temurin:17-jre 

WORKDIR /app 

COPY --from=build /app/target/*.jar app.jar EXPOSE 8080 ENTRYPOINT ["java", "-jar", "app.jar"] **Explanation** 

- First stage builds the JAR using Maven. 

- Second stage runs only the JAR. 

- Final image size is smaller. 

- Build tools are not included in runtime image. 

rohaanverse devops questions set Page 20 

## 16.2  Difference Between COPY and ADD in Dockerfile 

**COPY:** COPY copies files from local build context into the image. 

Example: COPY target/app.jar /app/app.jar 

**ADD:** ADD can do everything COPY does, plus: Extract local tar files automatically, Copy files from remote URLs Example: 

ADD app.tar.gz /app/ **Best Practice** 

Use COPY unless you specifically need ADD features. **Interview Answer** 

“COPY is used to copy local files into the Docker image. ADD has extra features like extracting tar files and downloading remote URLs. Best practice is to use COPY because it is simple and predictable.” 

rohaanverse devops questions set Page 21 

### 17. What is AWS? 

_very basic generally not asked, just adding it._ 

AWS stands for **Amazon Web Services** . It is a cloud computing platform that provides on-demand services like compute, storage, networking, database, security, monitoring, and DevOps tools. 

###### **Common AWS Services** 

- EC2: Virtual servers 

- S3: Object storage 

- IAM: Identity and access management 

- VPC: Networking 

- RDS: Managed database 

- ELB: Load balancing 

- CloudWatch: Monitoring 

- Lambda: Serverless compute 

- EKS: Managed Kubernetes 

- ECR: Docker image registry 

###### **Interview Answer** 

“AWS is a cloud platform that provides scalable and on-demand infrastructure services. It helps organizations avoid managing physical data centers and allows them to deploy applications globally with high availability and scalability.” 

rohaanverse devops questions set Page 22 

## 18. What is IAM? Define Various IAM Roles 

IAM stands for **Identity and Access Management** . It is used to manage access to AWS resources securely. 

**IAM Components** 

**1. IAM User:** An IAM user represents a person or application. Example: Developer, DevOps engineer, Jenkins user 

**2. IAM Group** 

A group is a collection of IAM users. 

Example: Developers group, Admin group, ReadOnly group **3. IAM Policy:** A policy is a JSON document that defines permissions. 

Example: 

{ 

"Effect": "Allow", 

"Action": "s3:ListBucket", 

"Resource": "*" 

} 

**4. IAM Role:** An IAM role is an identity with permissions that can be assumed by AWS services or users. Examples: 

- EC2 role to access S3 

- Lambda role to write logs to CloudWatch 

- EKS node role 

- Cross-account access role 

**Types of IAM Roles** 

**1. Service Role:** Used by AWS services, Example: EC2 accessing S3. 

rohaanverse devops questions set Page 23 

**2. Cross-account Role:** Allows access from one AWS account to another. 

**3. Federated Role:** Used with external identity providers like Azure AD, Okta, or SAML. 

**4. Application Role:** Used by applications running on AWS services. 

###### **Interview Answer** 

“IAM is used to securely manage authentication and authorization in AWS. IAM roles are temporary permissionbased identities that can be assumed by AWS services, users, or external identities. Roles are preferred over access keys because they provide temporary credentials.” 

rohaanverse devops questions set Page 24 

#### 19. Types of Load Balancers in AWS 

AWS Elastic Load Balancing provides mainly these load balancers: 

###### **1. Application Load Balancer** 

Works at Layer 7. 

Used for: HTTP, HTTPS, Path-based routing, Host-based routing, Microservices, Containers 

Example: example.com/api → API target group 

example.com/web → Web target group 

###### **2. Network Load Balancer** 

Works at Layer 4. 

Used for: 

- TCP, UDP, TLS, High performance, Low latency, Static IP requirement 

- **3. Gateway Load Balancer** 

Used for third-party virtual appliances. 

Examples: 

- Firewalls, Intrusion detection systems, Network security appliances 

- **4. Classic Load Balancer** 

Older generation load balancer. 

Supports basic Layer 4 and Layer 7 load balancing, but not recommended for new applications. 

**Interview Answer** 

“AWS has Application Load Balancer, Network Load Balancer, Gateway Load Balancer, and Classic Load Balancer. ALB is used for HTTP/HTTPS Layer 7 routing, NLB is used for high-performance TCP/UDP Layer 4 traffic, Gateway Load Balancer is used for security appliances, and Classic Load Balancer is legacy.” 

rohaanverse devops questions set Page 25 

# 20. What is the Maximum Size of an S3 Object? 

The maximum size of a single Amazon S3 object is: 5 TB For objects larger than 5 GB, AWS recommends using **multipart upload** . **Important Limits** 

- Maximum object size: **5 TB** 

- Maximum size for single PUT upload: **5 GB** 

- Multipart upload part size: **5 MB to 5 GB** 

- Maximum number of parts: **10,000** 

**Interview Answer** 

“The maximum size of an S3 object is 5 TB. However, a single PUT upload supports up to 5 GB, so for larger files we use multipart upload.” 

rohaanverse devops questions set Page 26 

## 21. What Are the Various Pipeline Stages in Jenkinsfile? 

A Jenkins pipeline usually contains the following stages: **Common Pipeline Stages** 

   **1. Checkout** 

      - Pull source code from Git. 

   **2. Build** 

      - Compile application. 

      - Example: Maven build. 

   **3. Unit Test** 

      - Run test cases. 

   **4. Code Quality** 

      - SonarQube analysis. 

   **5. Security Scan** 

      - Dependency scanning or image scanning. 

   **6. Package** 

      - Create JAR/WAR or artifact. 

   **7. Docker Build** 

      - Build Docker image. 

   **8. Docker Push** 

      - Push image to Docker registry like ECR or Docker Hub. 

   **9. Deploy** 

      - Deploy to Kubernetes, EC2, or other environment. 

**10. Smoke Test** 

   - Basic validation after deployment. 

###### **11. Notification** 

rohaanverse devops questions set Page 27 

###### • Send status to email, Slack, or Teams. **Sample Jenkinsfile** 

pipeline { agent any environment { IMAGE_NAME = "my-java-app" REGISTRY = "123456789012.dkr.ecr.apsouth-1.amazonaws.com" } stages { stage('Checkout') { steps { git branch: 'main', url: 'https://github.com/company/my-java-app.git' } } stage('Build') { steps { sh 'mvn clean package -DskipTests' } } stage('Unit Test') { steps { sh 'mvn test' } } stage('Docker Build') { 

rohaanverse devops questions set Page 28 

steps { 

sh 'docker build -t $IMAGE_NAME:$BUILD_NUMBER .' } 

} 

stage('Docker Push') { 

steps { 

sh ''' 

docker tag $IMAGE_NAME:$BUILD_NUMBER $REGISTRY/$IMAGE_NAME:$BUILD_NUMBER 

docker push $REGISTRY/$IMAGE_NAME: $BUILD_NUMBER 

''' 

} 

} 

stage('Deploy to Kubernetes') { 

steps { 

sh ''' 

kubectl set image deployment/my-java-app </span> my-java-app=$REGISTRY/$IMAGE_NAME: $BUILD_NUMBER 

''' 

} 

} } 

post { 

success { 

echo 'Pipeline completed successfully' 

} 

rohaanverse devops questions set Page 29 

###### failure { 

echo 'Pipeline failed' } } } 

###### **Interview Answer** 

“In Jenkins pipeline, we generally have checkout, build, test, code quality, package, Docker build, image push, deployment, smoke test, and notification stages. In my project, we used Jenkins to build Java applications, create Docker images, push them to registry, and deploy to Kubernetes.” 

rohaanverse devops questions set Page 30 

## 22. Application is Running But Not Accessible from Public Internet. How Do You Troubleshoot? 

This is a very important real-time question. **Step-by-Step Troubleshooting** 

###### **1. Check Application Status** 

First check if the application process or pod is running. For Kubernetes: 

kubectl get pods kubectl describe pod <pod-name> kubectl logs <pod-name> For EC2: 

systemctl status <service-name> ps -ef | grep java 

###### **2. Check Application Port** 

Verify application is listening on expected port. 

netstat -tulnp 

ss -tulnp Example: ss -tulnp | grep 8080 

###### **3. Check Local Access** 

From the same server or pod: curl localhost:8080 

rohaanverse devops questions set Page 31 

If this fails, application issue exists. 

###### **4. Check Security Group** 

For AWS EC2 or Load Balancer, check inbound rules. Example: 

- Port 80 open? 

- Port 443 open? 

- Port 8080 open if directly exposed? 

- Source allowed as 0.0.0.0/0 or required IP range? 

###### **5. Check NACL** 

Network ACL should allow inbound and outbound traffic. For HTTP: 

- Inbound 80/443 allowed 

- Outbound ephemeral ports allowed 

###### **6. Check Route Table** 

Public subnet should have route to Internet Gateway. 0.0.0.0/0 → Internet Gateway 

Private subnet should go through NAT Gateway for outbound internet. 

###### **7. Check Public IP or DNS** 

Verify whether instance has: 

- Public IP 

- Elastic IP 

- Correct DNS record 

###### **8. Check Load Balancer** 

rohaanverse devops questions set Page 32 

###### If using Load Balancer: 

- Check target group health 

- Check listener port 

- Check target port 

- Check health check path 

- Check SSL certificate 

- Check security group of LB and instance 

###### **9. Check Kubernetes Service and Ingress** 

For Kubernetes: 

kubectl get svc kubectl get ingress kubectl describe ingress <ingress-name> Check: 

- Service type 

- NodePort 

- LoadBalancer external IP 

- Ingress rules 

- Backend service mapping 

- Ingress controller logs 

###### **10. Check DNS** 

nslookup example.com dig example.com 

Verify DNS points to correct Load Balancer or public IP. **Interview Answer** 

rohaanverse devops questions set Page 33 

“I will troubleshoot layer by layer. First, I check whether the application is running and listening on the expected port. Then I test locally using curl. After that, I check firewall, security group, NACL, route table, public IP, load balancer listener, target group health, and DNS. If it is Kubernetes, I also check service, ingress, endpoints, and ingress controller logs.” 

rohaanverse devops questions set Page 34 

## 23. EC2 Instance Deployed with All Dependencies But Not Able to Access. How Do You Troubleshoot? 

###### **Step-by-Step Troubleshooting** 

###### **1. Check Instance State** 

Verify EC2 is running. 

aws ec2 describe-instances Or check in AWS Console. 

###### **2. Check System Status Checks** 

In EC2 console, check: 

- System status check 

- Instance status check 

If failed, there may be host-level or OS-level issue. 

###### **3. Check Public IP** 

If accessing from internet, EC2 should have: 

- Public IPv4 

- Elastic IP 

- Public DNS 

If instance is in private subnet, direct access from internet will not work. 

###### **4. Check Security Group** 

For SSH: 

Port 22 allowed from your IP For web application: 

rohaanverse devops questions set Page 35 

Port 80/443/8080 allowed 

###### **5. Check NACL** 

NACL must allow inbound and outbound traffic. For SSH: 

- Inbound port 22 

- Outbound ephemeral ports 

- For HTTP/HTTPS: 

- Inbound 80/443 

- Outbound ephemeral ports 

###### **6. Check Route Table** 

For public access: 

0.0.0.0/0 → Internet Gateway 

Subnet must be associated with the correct route table. 

###### **7. Check Internet Gateway** 

VPC should have an Internet Gateway attached. 

###### **8. Check Key Pair and SSH Command** 

Correct SSH command: 

ssh -i key.pem ec2-user@<public-ip> For Ubuntu: 

ssh -i key.pem ubuntu@<public-ip> For Amazon Linux: 

ssh -i key.pem ec2-user@<public-ip> Also check key permission: chmod 400 key.pem 

rohaanverse devops questions set Page 36 

###### **9. Check OS Firewall** 

Inside instance, firewall may block access. For Ubuntu: sudo ufw status For Linux firewalld: sudo firewall-cmd --list-all 

###### **10. Check Application Service** 

systemctl status nginx systemctl status docker systemctl status <app-service> Check logs: journalctl -u <service-name> 

###### **11. Check Application Port** 

ss -tulnp 

Check whether application is listening on: 

• 127.0.0.1 

- 0.0.0.0 

If app listens only on localhost, external access will fail. Correct binding should be: 0.0.0.0:8080 

###### **12. Check Disk, CPU, Memory** 

df -h free -m 

rohaanverse devops questions set Page 37 

top 

Low disk or memory can stop services. 

###### **Interview Answer** 

“I will first check whether the EC2 instance is running and passing status checks. Then I verify public IP, subnet type, route table, internet gateway, security group, NACL, and SSH key. If network is fine, I log in and check OS firewall, application service status, logs, and whether the application is listening on the correct port and interface.” 

rohaanverse devops questions set Page 38 

### 24. Types of Networking in Docker 

Docker provides different network drivers. 

###### **1. Bridge Network** 

Default network for containers on a single host. docker network create my-bridge 

Used when containers need to communicate on the same Docker host. 

###### **2. Host Network** 

Container uses the host machine’s network directly. docker run --network host nginx 

No network isolation. 

###### **3. None Network** 

Container has no network access. 

docker run --network none alpine 

Used for isolated workloads. 

###### **4. Overlay Network** 

Used in Docker Swarm for multi-host container communication. 

###### **5. Macvlan Network** 

Assigns MAC address to container and makes it appear as a physical device on the network. 

**Interview Answer** 

“Common Docker networks are bridge, host, none, overlay, and macvlan. Bridge is default for single-host communication, host shares host networking, none disables networking, and overlay is used for multi-host communication.” 

rohaanverse devops questions set Page 39 

