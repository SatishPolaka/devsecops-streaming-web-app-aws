In the ever-evolving landscape of software development and deployment, the integration of robust security practices into the development pipeline has become imperative. DevSecOps, an amalgamation of Development, Security, and Operations, emphasizes the integration of security measures throughout the software development lifecycle, promoting a proactive approach to mitigate potential vulnerabilities and threats.

This blog serves as a comprehensive guide to deploying a Hotstar clone—a popular streaming platform—using the principles of DevSecOps on Amazon Web Services (AWS). The deployment process encompasses the utilization of various tools and services, including Docker, Jenkins, Java, SonarQube, AWS CLI, Kubectl, and Terraform, to automate, secure, and streamline the deployment pipeline.

The journey begins with the setup of an AWS EC2 instance configured with Ubuntu, granting it a specific IAM role to facilitate the learning process. Subsequently, an automated script is crafted to install crucial tools and dependencies required for the deployment pipeline, ensuring efficiency and consistency in the setup process.

Central to this DevSecOps approach is the orchestration through Jenkins jobs, where stages are defined to execute tasks such as creating an Amazon EKS cluster, deploying the Hotstar clone application, and implementing security measures at various stages of the deployment.

The integration of security practices is a pivotal aspect of this process. Utilizing SonarQube, OWASP, and Docker Scout, the blog will elucidate how static code analysis, security checks, and container security scans are seamlessly embedded within the pipeline. These measures fortify the application against potential vulnerabilities, ensuring a robust and secure deployment.

GITHUB : [https://github.com/Aj7Ay/Hotstar-Clone.git](https://github.com/Aj7Ay/Hotstar-Clone.git)

#### Prerequisites

- AWS account setup
- Basic knowledge of AWS services
- Understanding of DevSecOps principles
- Familiarity with Docker, Jenkins, Java, SonarQube, AWS CLI, Kubectl, and Terraform,Docker Scout

#### Step-by-Step Deployment Process

##### Step 1: Setting up AWS EC2 Instance

- Creating an EC2 instance with Ubuntu AMI, t2.large, and 30 GB storage
- Assigning an IAM role with Admin access for learning purposes

##### Step 2: Installation of Required Tools on the Instance

- Writing a script to automate the installation of:

Docker
- Jenkins
- Java
- SonarQube container
- AWS CLI
- Kubectl
- Terraform

##### Step 3: Jenkins Job Configuration

- Creating Jenkins jobs for:

Creating an EKS cluster
- Deploying the Hotstar clone application

Configuring the Jenkins job stages:

- Sending files to SonarQube for static code analysis
- Running `npm install`
- Implementing OWASP for security checks
- Installing and running Docker Scout for container security
- Scanning files and Docker images with Docker Scout
- Building and pushing Docker images
- Deploying the application to the EKS cluster

##### Step 4: Clean-Up Process

- Removing the EKS cluster
- Deleting the IAM role
- Terminating the Ubuntu instance

### STEP 1A: Setting up AWS EC2 Instance and IAM Role

1. **Sign in to the AWS Management Console:** Access the AWS Management Console using your credentials
2. **Navigate to the EC2 Dashboard:** Click on the "Services" menu at the top of the page and select "EC2" under the "Compute" section. This will take you to the EC2 Dashboard.
3. **Launch Instance:** Click on the "Instances" link on the left sidebar and then click the "Launch Instance" button.
4. **Choose an Amazon Machine Image (AMI):** In the "Step 1: Choose an Amazon Machine Image (AMI)" section:

Select "AWS Marketplace" from the left-hand sidebar.
5. Search for "Ubuntu" in the search bar and choose the desired Ubuntu AMI (e.g., Ubuntu Server 22.04 LTS).
6. Click on "Select" to proceed.
7. **Choose an Instance Type:** In the "Step 2: Choose an Instance Type" section:

Scroll through the instance types and select "t2.large" from the list.
8. Click on "Next: Configure Instance Details" at the bottom.
9. **Configure Instance Details:** In the "Step 3: Configure Instance Details" section, you can leave most settings as default for now. However, you can configure settings like the network, subnet, IAM role, etc., according to your requirements.

Once done, click on "Next: Add Storage."
10. **Add Storage:** In the "Step 4: Add Storage" section:

You can set the size of the root volume (usually /dev/sda1) to 30 GB by specifying the desired size in the "Size (GiB)" field.
11. Customize other storage settings if needed.
12. Click on "Next: Add Tags" when finished.
13. **Add Tags (Optional):** In the "Step 5: Add Tags" section, you can add tags to your instance for better identification and management. This step is optional but recommended for organizational purposes.

Click on "Next: Configure Security Group" when done.
14. **Configure Security Group:** In the "Step 6: Configure Security Group" section:

Create a new security group or select an existing one.
15. Ensure that at least SSH (port 22) is open for inbound traffic to allow remote access.
16. You might also want to open other ports as needed for your application's requirements.
17. Click on "Review and Launch" when finished.
18. **Review and Launch:** Review the configuration details of your instance. If everything looks good:

Click on "Launch" to proceed.
19. A pop-up will prompt you to select or create a key pair. Choose an existing key pair or create a new one.
20. Finally, click on "Launch Instances."
21. **Accessing the Instance:** Once the instance is launched, you can connect to it using SSH. Use the private key associated with the selected key pair to connect to the instance's public IP or DNS address.

### STEP 1B: IAM ROLE

Search for IAM in the search bar of AWS and click on roles.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1701788356974/d4f64b19-c42e-46ca-b2a5-470976c4403e.png?auto=compress,format&format=webp&auto=compress,format&format=webp)

Click on Create Role

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1701788553074/3f9d2609-dab2-451a-9283-992305c84124.png?auto=compress,format&format=webp&auto=compress,format&format=webp)

Select entity type as AWS service

Use case as EC2 and click on Next.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1701788684513/436954d5-ce61-420b-b882-5a37b3dc6b40.png?auto=compress,format&format=webp&auto=compress,format&format=webp)

For permission policy select Administrator Access (Just for learning purpose), click Next.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1701788880922/d5ad58eb-aa16-4755-a163-42d54ec5c4a9.png?auto=compress,format&format=webp&auto=compress,format&format=webp)

Provide a Name for Role and click on Create role.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1701789046126/d0610edd-f1fd-4c47-9fbe-e52be618dcda.png?auto=compress,format&format=webp&auto=compress,format&format=webp)

Role is created.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1701789159661/ecdaba8f-64f9-4745-ba83-9eed724e07b9.png?auto=compress,format&format=webp&auto=compress,format&format=webp)

Now Attach this role to Ec2 instance that we created earlier, so we can provision cluster from that instance.

Go to EC2 Dashboard and select the instance.

Click on Actions --> Security --> Modify IAM role.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1701789375582/9d936532-6404-4587-9f3e-b25be39095c8.png?auto=compress,format&format=webp&auto=compress,format&format=webp)

Select the Role that created earlier and click on Update IAM role.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1701789544258/b3c244ff-b138-43b1-90d2-3faca8a7d07a.png?auto=compress,format&format=webp&auto=compress,format&format=webp)

Connect the instance to Mobaxtreme or Putty.

### Step 2: Installation of Required Tools on the Instance

Scripts to install Required tools

```
sudo su    #Into root
vi script1.sh
```

Script1 for Java,Jenkins,Docker

```
#!/bin/bash
sudo apt update -y
wget -O - https://packages.adoptium.net/artifactory/api/gpg/key/public | tee /etc/apt/keyrings/adoptium.asc
echo "deb &#91;signed-by=/etc/apt/keyrings/adoptium.asc] https://packages.adoptium.net/artifactory/deb $(awk -F= '/^VERSION_CODENAME/{print$2}' /etc/os-release) main" | tee /etc/apt/sources.list.d/adoptium.list
sudo apt update -y
sudo apt install temurin-17-jdk -y
/usr/bin/java --version
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null
echo deb &#91;signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt-get update -y
sudo apt-get install jenkins -y
sudo systemctl start jenkins
#install docker
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg -y
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
# Add the repository to Apt sources:
echo \
  "deb &#91;arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
sudo usermod -aG docker ubuntu
newgrp docker
```

Run script by providing permissions

```
sudo chmod 777 script1.sh
sh script1.sh
```

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1701790031031/61125e69-a063-4a4c-bedc-0dd648b3ee5a.png?auto=compress,format&format=webp&auto=compress,format&format=webp)

Script 2 for Terraform,kubectl,Aws cli

```
vi script2.sh
```

Script 2

```
#!/bin/bash
#install terraform
sudo apt install wget -y
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb &#91;signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform

#install Kubectl on Jenkins
sudo apt update
sudo apt install curl -y
curl -LO https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client

#install Aws cli
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
sudo apt-get install unzip -y
unzip awscliv2.zip
sudo ./aws/install
```

Give permissions

```
sudo chmod 777 script2.sh
sh script2.sh
```

Now Run sonarqube container

```
sudo chmod 777 /var/run/docker.sock
docker run -d --name sonar -p 9000:9000 sonarqube:lts-community
```

Ec2 is created in the Aws console

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1698386455304/196d902d-a372-4f96-83f5-80824386e914.png?auto=compress,format&format=webp&auto=compress,format&format=webp)

Now copy the public IP address of ec2 and paste it into the browser

```
Ec2-ip:8080 #you will Jenkins login page
```

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1697360593197/f55ab19d-1542-419a-a6c5-ec6a7dbf7681.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Connect your Instance to Putty or Mobaxtreme and provide the below command for the Administrator password

```
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1697360633086/26dcc42b-6cdf-40ae-959f-e5b39f435bcc.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Now, install the suggested plugins.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1697360736874/c90b64c7-91ee-4305-aafb-19fd20a7287f.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Jenkins will now get installed and install all the libraries.

Create an admin user

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1697360809229/f1b870dd-c670-4d60-9d6c-2e0b97b2d659.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Click on save and continue.

Jenkins Dashboard

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1697360902428/86a1a058-5365-4d8d-b12f-dc3a0e8a5e9a.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Now Copy the public IP again and paste it into a new tab in the browser with 9000

```
ec2-ip:9000  #runs sonar container
```

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1694159822624/f07bd773-5992-4b88-b849-ffcea2891b8e.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Enter username and password, click on login and change password

```
username admin
password admin
```

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1694159867860/7425ab62-8978-4dbb-a5c5-d0eb3362c15f.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Update New password, This is Sonar Dashboard.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1694159887297/6e055b5c-13ea-405f-bc13-1234b05bf2ff.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Now go to Putty and see whether it's installed docker, Terraform, Aws cli, Kubectl or not.

```
docker --version 
aws --version
terraform --version
kubectl version
```

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1698387020197/9d1f8a55-82a9-4306-b970-aabb7308c5b3.png?auto=compress,format&format=webp&auto=compress,format&format=webp)

### Step 3: Jenkins Job Configuration

### Step 3A: EKS Provision job

That is done now go to Jenkins and add a terraform plugin to provision the AWS EKS using the Pipeline Job.

Go to Jenkins dashboard --> Manage Jenkins --> Plugins

Available Plugins, Search for Terraform and install it.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1698387271864/671e90e7-dc1c-4892-ac48-4d2a493c62d2.png?auto=compress,format&format=webp&auto=compress,format&format=webp)

Go to Putty and use the below command

let's find the path to our Terraform (we will use it in the tools section of Terraform)

```
which terraform
```

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1695810080866/ec83d246-ae2a-4dad-9567-52ce72a030d9.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Now come back to Manage Jenkins --> Tools

Add the terraform in Tools

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1695810201199/e9e140d6-e32c-4838-9e98-cea477ca03ac.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Apply and save.

CHANGE YOUR S3 BUCKET NAME IN THE  BACKEND.TF

Now create a new job for the Eks provision

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1698387544343/e04a8b82-1e8f-4d3b-81c0-8db64808e895.png?auto=compress,format&format=webp&auto=compress,format&format=webp)

I want to do this with build parameters to apply and destroy while building only.

you have to add this inside job like the below image

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1698387835315/340c7e83-010d-4bc6-8d6d-516e8b0afbd5.png?auto=compress,format&format=webp&auto=compress,format&format=webp)

Let's add a pipeline

```
pipeline{
    agent any
    stages {
        stage('Checkout from Git'){
            steps{
                git branch: 'main', url: 'https://github.com/Aj7Ay/Hotstar-Clone.git'
            }
        }
        stage('Terraform version'){
             steps{
                 sh 'terraform --version'
             }
        }
        stage('Terraform init'){
             steps{
                 dir('EKS_TERRAFORM') {
                      sh 'terraform init'
                   }
             }
        }
        stage('Terraform validate'){
             steps{
                 dir('EKS_TERRAFORM') {
                      sh 'terraform validate'
                   }
             }
        }
        stage('Terraform plan'){
             steps{
                 dir('EKS_TERRAFORM') {
                      sh 'terraform plan'
                   }
             }
        }
        stage('Terraform apply/destroy'){
             steps{
                 dir('EKS_TERRAFORM') {
                      sh 'terraform ${action} --auto-approve'
                   }
             }
        }
    }
}
```

let’s apply and save and Build with parameters and select action as apply

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1698388312965/fcdc9a2e-661a-427c-8eaa-8348402c125c.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Stage view it will take max 10mins to provision

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1698388453862/ee7f1fe5-c14f-46f9-90af-0bcaead82d7f.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Check in Your Aws console whether it created EKS or not.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1698388536401/53bbe5a2-12df-45ad-b733-be33a97ed46c.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Ec2 instance is created for the Node group

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1698399114464/0de48def-b2d5-4200-aae4-ed9242ca8625.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

### Step 3B: Hotstar job

**Plugins installation & setup (Java, Sonar, Nodejs, owasp, Docker)**

Go to Jenkins dashboard

Manage Jenkins –> Plugins –> Available Plugins

Search for the Below Plugins

`Eclipse Temurin installer`

`Sonarqube Scanner`

`NodeJs`

`Owasp Dependency-Check`

`Docker`

`Docker Commons`

`Docker Pipeline`

`Docker API`

`Docker-build-step`

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1698389012789/66410a56-a04c-4929-a17a-56b955a24bec.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1698389024477/0c137355-7933-4757-8d4f-0e24abbdc547.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

### Configure in Global Tool Configuration

Goto Manage Jenkins → Tools → Install JDK(17) and NodeJs(16)→ Click on Apply and Save

> **NOTE: USE ONLY NODE JS 16**

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1694160282666/7565037d-cf4f-4034-b55a-7028e580e3f8.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1695403120569/3010e514-d64c-438a-85eb-d340ed5d3331.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

For Sonarqube use the latest version

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1694161414550/efa6ef74-29e5-41c4-a81e-e6c528048c9f.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

For Owasp use the 9.0.7 version

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1704295858038/323b8b3d-6a22-45f8-a5ad-a24eaefae096.png?auto=compress,format&format=webp)

Use the latest version of Docker

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1694163030620/59df4527-29d4-41df-8dcd-501e04fda7eb.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Click apply and save.

### Configure Sonar Server in Manage Jenkins

Grab the Public IP Address of your EC2 Instance, Sonarqube works on Port 9000, so <Public IP>:9000. Goto your Sonarqube Server. Click on Administration → Security → Users → Click on Tokens and Update Token → Give it a name → and click on Generate Token

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1694160792404/611ddf2a-9c2c-414a-ad3a-2ba84f8942ca.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

click on update Token

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1694160866134/49f34dd2-de41-455c-aee0-f1ffe13d8488.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Create a token with a name and generate

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1694160967625/a96320b2-3eda-411e-bb44-20092b8a79ec.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

copy Token

Goto Jenkins Dashboard → Manage Jenkins → Credentials → Add Secret Text. It should look like this

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1694161147409/35b423f8-e7e4-402e-895b-cd1869b8a170.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

You will this page once you click on create

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1694161221410/9a7a6f3f-fd40-4bbb-8857-bf2ffb8e6895.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Now, go to Dashboard → Manage Jenkins → System and Add like the below image.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1694161318710/738bd6ea-c374-4c76-9234-5ec09cfe754f.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Click on Apply and Save

In the Sonarqube Dashboard add a quality gate also

Administration–> Configuration–>Webhooks

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1694242716931/c913bcc3-07c6-4e68-b73b-5ec04c63d4d6.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Click on Create

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1694242794858/85015d2b-1c59-435a-b058-1db98f215b18.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Add details

```
#in url section of quality gate
http:&#47;&#47;jenkins-public-ip:8080>/sonarqube-webhook/
```

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1694253241413/c6d214b6-86ad-4561-8d49-3739ac5fe66f.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Now add Docker credentials to the Jenkins to log in and push the image

Manage Jenkins –> Credentials –> global –> add credential

Add DockerHub Username and Password under Global Credentials

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1694163085161/2dfb909a-61a8-4122-9292-87a2742bb8d9.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Create.

### Pipeline upto Docker

Now let’s create a new job for our pipeline

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1704296031416/c4406ab8-f1ab-422d-8753-22b53f2b1950.png?auto=compress,format&format=webp)

Before Adding pipeline install Docker Scout

```
docker login    #use credentials to login
curl -sSfL https://raw.githubusercontent.com/docker/scout-cli/main/install.sh | sh -s -- -b /usr/local/bin
```

Add this to Pipeline

```
pipeline{
    agent any
    tools{
        jdk 'jdk17'
        nodejs 'node16'
    }
    environment {
        SCANNER_HOME=tool 'sonar-scanner'
    }
    stages {
        stage('clean workspace'){
            steps{
                cleanWs()
            }
        }
        stage('Checkout from Git'){
            steps{
                git branch: 'main', url: 'https://github.com/Aj7Ay/Hotstar-Clone.git'
            }
        }
        stage("Sonarqube Analysis "){
            steps{
                withSonarQubeEnv('sonar-server') {
                    sh ''' $SCANNER_HOME/bin/sonar-scanner -Dsonar.projectName=Hotstar \
                    -Dsonar.projectKey=Hotstar'''
                }
            }
        }
        stage("quality gate"){
           steps {
                script {
                    waitForQualityGate abortPipeline: false, credentialsId: 'Sonar-token'
                }
            }
        }
        stage('Install Dependencies') {
            steps {
                sh "npm install"
            }
        }
        stage('OWASP FS SCAN') {
            steps {
                dependencyCheck additionalArguments: '--scan ./ --disableYarnAudit --disableNodeAudit', odcInstallation: 'DP-Check'
                dependencyCheckPublisher pattern: '**/dependency-check-report.xml'
            }
        }
        stage('Docker Scout FS') {
            steps {
                script{
                   withDockerRegistry(credentialsId: 'docker', toolName: 'docker'){
                       sh 'docker-scout quickview fs://.'
                       sh 'docker-scout cves fs://.'
                   }
                }   
            }
        }
        stage("Docker Build & Push"){
            steps{
                script{
                   withDockerRegistry(credentialsId: 'docker', toolName: 'docker'){
                       sh "docker build -t hotstar ."
                       sh "docker tag hotstar sevenajay/hotstar:latest "
                       sh "docker push sevenajay/hotstar:latest"
                    }
                }
            }
        }
        stage('Docker Scout Image') {
            steps {
                script{
                   withDockerRegistry(credentialsId: 'docker', toolName: 'docker'){
                       sh 'docker-scout quickview sevenajay/hotstar:latest'
                       sh 'docker-scout cves sevenajay/hotstar:latest'
                       sh 'docker-scout recommendations sevenajay/hotstar:latest'
                   }
                }   
            }
        }
        stage("deploy_docker"){
            steps{
                sh "docker run -d --name hotstar -p 3000:3000 sevenajay/hotstar:latest"
            }
        }
    }
}
```

Click on Apply and save.

Build now

Stage view

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1704296298202/a483f817-44dd-48b4-884b-c5ce742acbaa.png?auto=compress,format&format=webp)

To see the report, you can go to Sonarqube Server and go to Projects.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1704296446563/538fab63-0400-4dde-97dc-0470ad4e6e78.png?auto=compress,format&format=webp)

You can see the report has been generated and the status shows as passed. You can see that there are 854 lines it scanned. To see a detailed report, you can go to issues.

OWASP, You will see that in status, a graph will also be generated and Vulnerabilities.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1704296542521/016fc753-74f8-447a-82f7-ed2b79b17a6c.png?auto=compress,format&format=webp)

Let's See Docker Scout File scan report

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1704296720943/17b02d7c-8954-4cf0-83ec-5bfc6d5b9dac.png?auto=compress,format&format=webp)

When you log in to Dockerhub, you will see a new image is created

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1704296972147/513048e5-3fc8-41b5-9938-56c03b444fb7.png?auto=compress,format&format=webp)

Let's See Docker Scout Image analysis

Quickview

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1704297064818/5e63bf0c-034d-42d5-bd2f-c0df1da0a6c0.png?auto=compress,format&format=webp)

Cves

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1704297121885/3ae49b5a-6b67-4288-98a4-1c0fa644ce0d.png?auto=compress,format&format=webp)

Recommendations

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1704297184269/1934eddd-1d2d-441f-9c3e-26d43070e20f.png?auto=compress,format&format=webp)

Deploy to Container

```
ec2-ip:3000
```

Output

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1704297859314/8c8bf02e-805a-48f1-9de8-36b5b39f894f.png?auto=compress,format&format=webp)

Go to Putty of your Jenkins instance SSH and enter the below command

```
aws eks update-kubeconfig --name CLUSTER NAME --region CLUSTER REGION
aws eks update-kubeconfig --name EKS_CLOUD --region ap-south-1
```

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1698392987881/88cf8825-d4e7-4929-a59c-69e9926191b5.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Let’s see the nodes

```
kubectl get nodes
```

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1698393126074/bba0a142-a226-4534-851e-f1badfaad42e.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Now Give this command in CLI

```

cat /root/.kube/config
```

Copy the config file to Jenkins master or the local file manager and save it

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1694164048426/b0b0152d-aca6-474f-8d88-a9c28dd9d703.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

copy it and save it in documents or another folder save it as secret-file.txt

> Note: create a secret-file.txt in your file explorer save the config in it and use this at the kubernetes credential section.

Install Kubernetes Plugin, Once it’s installed successfully

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1694163896514/5edda1d6-b9a3-45c2-9bcf-e677939191cf.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

goto manage Jenkins –> manage credentials –> Click on Jenkins global –> add credentials

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1694163948237/0e01b94e-c1e4-4fd2-8f5d-730df240a5b5.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

final step to deploy on the Kubernetes cluster

```
stage('Deploy to kubernets'){
            steps{
                script{
                    dir('K8S') {
                        withKubeConfig(caCertificate: '', clusterName: '', contextName: '', credentialsId: 'k8s', namespace: '', restrictKubeConfigAccess: false, serverUrl: '') {
                                sh 'kubectl apply -f deployment.yml'
                                sh 'kubectl apply -f service.yml'
                        }   
                    }
                }
            }
        }
```

Give the command after pipeline success

```
kubectl get all
```

 

> Add Load balancer IP address to cluster ec2 instance security group and copy load balancer Link and open in a browser

You will see output like this.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1704298850132/2d6cf25f-f61b-4f02-8d6c-1cbd7b47c7d6.png?auto=compress,format&format=webp)

### Step 4: Destruction

Now Go to Jenkins Dashboard and click on Terraform-Eks job

And build with parameters and destroy action

It will delete the EKS cluster that provisioned

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1698399598448/204f38c2-0648-4f6a-ae6d-b515b7be44e9.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

After 10 minutes cluster will delete and wait for it. Don’t remove ec2 instance till that time.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1698399679258/32dcb600-650a-4860-9841-071e1010cf03.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Cluster deleted

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1698399811501/7336274d-c95a-4ef7-83f4-ac85d382ca7c.png?auto=compress,format&format=webp&auto=compress,format&format=webp&auto=compress,format&format=webp)

Delete the Ec2 instance & IAM role.

Check the load balancer also if it is deleted or not.

Congratulations on completing the journey of deploying your Hotstar clone using DevSecOps practices on AWS! This process has highlighted the power of integrating security measures seamlessly into the deployment pipeline, ensuring not only efficiency but also a robust shield against potential threats.

**Key Highlights:**

- Leveraging AWS services, Docker, Jenkins, and security tools, we orchestrated a secure and automated deployment pipeline.
- Implementing DevSecOps principles helped fortify the application against vulnerabilities through continuous security checks.
- The seamless integration of static code analysis, container security, and automated deployment showcases the strength of DevSecOps methodologies.

**What's Next?** Continue exploring the realm of DevSecOps and cloud technologies. Experiment with new tools, refine your deployment pipelines, and delve deeper into securing your applications effectively.

**Stay Connected:** We hope this guide has been insightful and valuable for your learning journey. Don't hesitate to reach out with questions, feedback, or requests for further topics. Follow us on [Your Social Media Handles] for more tech tutorials, guides, and updates.

Thank you for embarking on this DevSecOps journey with us. Keep innovating, securing, and deploying your applications with confidence!