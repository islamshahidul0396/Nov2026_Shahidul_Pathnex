# Day 29 - Real-World Mini Project

Complete the following:

day29-pathnex/
│
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
│
├── ansible/
│   ├── inventory
│   └── nginx-playbook.yml
│
├── kubernetes/
│   └── deployment-service.yml
│
└── scripts/
    └── system-check.sh


provider "aws" {
  region = var.aws_region
}

# Get latest Ubuntu 24.04 AMI
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

# Create Key Pair
resource "aws_key_pair" "pathnex_key" {
  key_name   = "pathnex-key"
  public_key = file(var.public_key_path)
}

# Create Security Group
resource "aws_security_group" "pathnex_sg" {
  name        = "pathnex-security-group"
  description = "Allow SSH and HTTP access"

  ingress {
    description = "SSH access"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [var.allowed_ssh_cidr]
  }

  ingress {
    description = "HTTP access"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "Pathnex-SG"
  }
}

# Create EC2 Instance
resource "aws_instance" "pathnex_ec2" {
  ami                    = data.aws_ami.ubuntu.id
  instance_type          = var.instance_type
  key_name               = aws_key_pair.pathnex_key.key_name
  vpc_security_group_ids = [aws_security_group.pathnex_sg.id]

  root_block_device {
    volume_size = 20
    volume_type = "gp3"
  }

  tags = {
    Name = "Pathnex-DevOps-Server"
  }
}

# Create additional EBS Volume
resource "aws_ebs_volume" "pathnex_ebs" {
  availability_zone = aws_instance.pathnex_ec2.availability_zone
  size              = 20
  type              = "gp3"

  tags = {
    Name = "Pathnex-Data-Volume"
  }
}

# Attach EBS Volume
resource "aws_volume_attachment" "pathnex_attachment" {
  device_name = "/dev/sdf"
  volume_id   = aws_ebs_volume.pathnex_ebs.id
  instance_id = aws_instance.pathnex_ec2.id
}

# variables.tf
variable "aws_region" {
  description = "AWS deployment region"
  type        = string
  default     = "us-east-1"
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "c5.xlarge"
}

variable "public_key_path" {
  description = "Path to SSH public key"
  type        = string
  default     = "~/.ssh/pathnex-key.pub"
}

variable "allowed_ssh_cidr" {
  description = "Your public IP in CIDR format"
  type        = string
}

# outputs.tf
output "ec2_public_ip" {
  description = "EC2 Public IP"
  value       = aws_instance.pathnex_ec2.public_ip
}

output "ec2_private_ip" {
  description = "EC2 Private IP"
  value       = aws_instance.pathnex_ec2.private_ip
}

output "ec2_instance_id" {
  value = aws_instance.pathnex_ec2.id
}

output "ebs_volume_id" {
  value = aws_ebs_volume.pathnex_ebs.id
}

#terraform.tfvars
allowed_ssh_cidr = "YOUR_PUBLIC_IP/32"

cd terraform

terraform init

terraform fmt

terraform validate

terraform plan

terraform apply

terraform output

ssh -i ~/.ssh/pathnex-key ubuntu@<PUBLIC_IP>

## Ansible
webservers.ini
[webservers]
pathnex-server ansible_host=<EC2_PUBLIC_IP> ansible_user=ubuntu

[webservers:vars]
ansible_ssh_private_key_file=~/.ssh/pathnex-key
ansible_python_interpreter=/usr/bin/python3

ansible/nginx-laybook.yml

---
- name: Configure Pathnex Web Server
  hosts: webservers
  become: yes

  tasks:

    - name: Update apt packages
      apt:
        update_cache: yes

    - name: Install Nginx
      apt:
        name: nginx
        state: present

    - name: Deploy Pathnex HTML page
      copy:
        content: |
          <!DOCTYPE html>
          <html>
          <head>
            <title>Pathnex DevOps</title>
          </head>
          <body>
            <h1>Welcome to Pathnex</h1>
            <h2>DevOps Mini Project - Day 29</h2>
          </body>
          </html>
        dest: /var/www/html/index.html
        owner: www-data
        group: www-data
        mode: '0644'

    - name: Start and enable Nginx
      service:
        name: nginx
        state: started
        enabled: yes

cd ansible

ansible -i inventory webservers -m ping

ansible-playbook -i inventory nginx-playbook.yml


## Kubernetes
kubernetes/deployment-service.yml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: pathnex-deployment
  labels:
    app: pathnex
spec:
  replicas: 2

  selector:
    matchLabels:
      app: pathnex

  template:
    metadata:
      labels:
        app: pathnex

    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80

---
apiVersion: v1
kind: Service
metadata:
  name: pathnex-service

spec:
  type: NodePort

  selector:
    app: pathnex

  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
      protocol: TCP



## Shell Script
Script/system_check.sh

#!/bin/bash

echo "======================================"
echo "       PATHNEX SYSTEM MONITORING"
echo "======================================"

# 1. CPU Check
echo ""
echo "1. CPU USAGE"
top -bn1 | grep "Cpu(s)" | head -1

# 2. Memory Check
echo ""
echo "2. MEMORY USAGE"
free -h

# 3. Disk Check
echo ""
echo "3. DISK USAGE"
df -h

# 4. IP Address
echo ""
echo "4. SERVER IP ADDRESS"
hostname -I

# 5. Top Process
echo ""
echo "5. TOP 5 PROCESSES BY CPU"
ps -eo pid,comm,%cpu,%mem --sort=-%cpu | head -6

echo ""
echo "======================================"
echo "    SYSTEM CHECK COMPLETED"
echo "======================================"

## Jenkins Pipeline 
You will learn how to **combine all tasks into a realistic Jenkins Pipeline**. with proper stages and tags.


pipeline {

    agent any

    // Global environment variables
    environment {
        INSTITUTE_NAME = "Pathnex"
        TEAM           = "DevOps"
        ENV            = "prod"
        PROJECT        = "Pathnex-Training"

        AWS_DEFAULT_REGION = "us-east-1"
    }

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {

        // =====================================
        // STAGE 1: INFRASTRUCTURE
        // =====================================

        stage('Infrastructure') {

            steps {

                echo "=================================="
                echo "Institute: ${INSTITUTE_NAME}"
                echo "Team: ${TEAM}"
                echo "Environment: ${ENV}"
                echo "Project: ${PROJECT}"
                echo "=================================="

                dir('terraform') {

                    script {

                        withCredentials([
                            [$class: 'AmazonWebServicesCredentialsBinding',
                             credentialsId: 'aws-prod']
                        ]) {

                            sh '''
                                terraform init

                                terraform fmt -check

                                terraform validate

                                terraform plan

                                terraform apply -auto-approve
                            '''

                            // Capture EC2 Public IP
                            env.EC2_PUBLIC_IP = sh(
                                script: 'terraform output -raw ec2_public_ip',
                                returnStdout: true
                            ).trim()

                            echo "EC2 Public IP: ${env.EC2_PUBLIC_IP}"
                        }
                    }
                }
            }
        }

        // =====================================
        // STAGE 2: APPLICATION DEPLOYMENT
        // =====================================

        stage('App Deployment') {

            steps {

                script {

                    // Configure SSH credentials
                    withCredentials([
                        sshUserPrivateKey(
                            credentialsId: 'pathnex-ssh-key',
                            keyFileVariable: 'SSH_KEY',
                            usernameVariable: 'SSH_USER'
                        )
                    ]) {

                        // Create Ansible inventory
                        sh '''
                            cat > ansible/inventory <<EOF
[webservers]
pathnex-server ansible_host=${EC2_PUBLIC_IP} ansible_user=${SSH_USER} ansible_ssh_private_key_file=${SSH_KEY}

[webservers:vars]
ansible_python_interpreter=/usr/bin/python3
EOF
                        '''

                        // Run Ansible
                        sh '''
                            ansible -i ansible/inventory webservers -m ping

                            ansible-playbook \
                              -i ansible/inventory \
                              ansible/nginx-playbook.yml
                        '''
                    }

                    // Deploy Kubernetes resources
                    withCredentials([
                        file(
                            credentialsId: 'pathnex-kubeconfig',
                            variable: 'KUBECONFIG'
                        )
                    ]) {

                        sh '''
                            kubectl cluster-info

                            kubectl apply \
                              -f kubernetes/deployment-service.yml

                            kubectl rollout status \
                              deployment/pathnex-deployment \
                              --timeout=180s

                            kubectl get pods

                            kubectl get services
                        '''
                    }
                }
            }
        }

        // =====================================
        // STAGE 3: MONITORING CHECKS
        // =====================================

        stage('Monitoring Checks') {

            steps {

                echo "Starting Pathnex System Monitoring"

                script {

                    withCredentials([
                        sshUserPrivateKey(
                            credentialsId: 'pathnex-ssh-key',
                            keyFileVariable: 'SSH_KEY',
                            usernameVariable: 'SSH_USER'
                        )
                    ]) {

                        // Copy monitoring script to EC2
                        sh '''
                            chmod +x scripts/system-check.sh

                            scp -o StrictHostKeyChecking=no \
                              -i "$SSH_KEY" \
                              scripts/system-check.sh \
                              ${SSH_USER}@${EC2_PUBLIC_IP}:/tmp/system-check.sh
                        '''

                        // Execute monitoring script remotely
                        sh '''
                            ssh -o StrictHostKeyChecking=no \
                              -i "$SSH_KEY" \
                              ${SSH_USER}@${EC2_PUBLIC_IP} \
                              'bash /tmp/system-check.sh'
                        '''
                    }
                }
            }
        }
    }

    // =====================================
    // POST BUILD ACTIONS
    // =====================================

    post {

        success {

            echo """
            ==================================
            BUILD SUCCESSFUL
            Institute: ${INSTITUTE_NAME}
            Team: ${TEAM}
            Environment: ${ENV}
            Project: ${PROJECT}
            EC2 IP: ${env.EC2_PUBLIC_IP}
            ==================================
            """
        }

        failure {

            echo """
            ==================================
            BUILD FAILED
            Institute: ${INSTITUTE_NAME}
            Team: ${TEAM}
            Environment: ${ENV}
            Project: ${PROJECT}
            ==================================
            """
        }

        always {
            echo "Pathnex DevOps Pipeline Completed"
        }
    }
}

withCredentials([
    [$class: 'AmazonWebServicesCredentialsBinding',
     credentialsId: 'aws-prod'],

    sshUserPrivateKey(
        credentialsId: 'pathnex-ssh-key',
        keyFileVariable: 'SSH_KEY',
        usernameVariable: 'SSH_USER'
    ),

    string(
        credentialsId: 'pathnex-ssh-cidr',
        variable: 'SSH_ALLOWED_CIDR'
    )
]) {
    sh '''
        ssh-keygen -y -f "$SSH_KEY" > pathnex-key.pub

        export TF_VAR_public_key_path="$WORKSPACE/terraform/pathnex-key.pub"
        export TF_VAR_allowed_ssh_cidr="$SSH_ALLOWED_CIDR"

        terraform init
        terraform fmt -check
        terraform validate
        terraform plan
        terraform apply -auto-approve
    '''
}



## GitLab CI
You will learn how to **combine all tasks in a realistic GitLab CI pipeline**.

stages:
  - infrastructure
  - app_deployment
  - monitoring_checks

# Global variables
variables:
  INSTITUTE_NAME: "Pathnex"
  TEAM: "DevOps"
  ENV: "prod"
  PROJECT: "Pathnex-Training"
  AWS_DEFAULT_REGION: "us-east-1"

# ==========================================
# STAGE 1: INFRASTRUCTURE
# ==========================================

infrastructure:
  stage: infrastructure

  image:
    name: hashicorp/terraform:1.9
    entrypoint: [""]

  before_script:
    - echo "Institute: $INSTITUTE_NAME"
    - echo "Team: $TEAM"
    - echo "Environment: $ENV"
    - echo "Project: $PROJECT"
    - cd terraform

  script:
    - terraform init
    - terraform fmt -check
    - terraform validate
    - terraform plan
    - terraform apply -auto-approve
    - EC2_PUBLIC_IP=$(terraform output -raw ec2_public_ip)
    - echo "EC2_PUBLIC_IP=$EC2_PUBLIC_IP" > ../ec2.env
    - echo "EC2 Created Successfully: $EC2_PUBLIC_IP"

  artifacts:
    reports:
      dotenv: ec2.env
    expire_in: 1 day

  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'


# ==========================================
# STAGE 2: APPLICATION DEPLOYMENT
# ==========================================

app_deployment:
  stage: app_deployment

  image:
    name: alpine:3.20

  needs:
    - job: infrastructure
      artifacts: true

  before_script:
    - apk add --no-cache python3 py3-pip ansible openssh-client curl bash
    - pip3 install --break-system-packages kubernetes
    - curl -fsSLo /usr/local/bin/kubectl
      "https://dl.k8s.io/release/v1.31.0/bin/linux/amd64/kubectl"
    - chmod +x /usr/local/bin/kubectl

    - echo "Starting Application Deployment"
    - echo "EC2 IP: $EC2_PUBLIC_IP"

  script:

    # Configure SSH
    - chmod 400 "$SSH_PRIVATE_KEY"
    - mkdir -p ~/.ssh
    - ssh-keyscan -H "$EC2_PUBLIC_IP" >> ~/.ssh/known_hosts

    # Create Ansible inventory
    - |
      cat > ansible/inventory <<EOF
      [webservers]
      pathnex-server ansible_host=$EC2_PUBLIC_IP ansible_user=ubuntu ansible_ssh_private_key_file=$SSH_PRIVATE_KEY

      [webservers:vars]
      ansible_python_interpreter=/usr/bin/python3
      EOF

    # Ansible deployment
    - ansible -i ansible/inventory webservers -m ping
    - ansible-playbook -i ansible/inventory ansible/nginx-playbook.yml

    # Kubernetes deployment
    - export KUBECONFIG="$KUBE_CONFIG"
    - kubectl cluster-info
    - kubectl apply -f kubernetes/deployment-service.yml
    - kubectl rollout status deployment/pathnex-deployment --timeout=180s
    - kubectl get pods
    - kubectl get services

    - echo "Application Deployment Completed Successfully"

  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'


# ==========================================
# STAGE 3: MONITORING CHECKS
# ==========================================

monitoring_checks:
  stage: monitoring_checks

  image:
    name: alpine:3.20

  needs:
    - job: infrastructure
      artifacts: true
    - job: app_deployment

  before_script:
    - apk add --no-cache openssh-client bash
    - echo "Starting Pathnex System Monitoring"

  script:

    # Configure SSH
    - chmod 400 "$SSH_PRIVATE_KEY"
    - mkdir -p ~/.ssh
    - ssh-keyscan -H "$EC2_PUBLIC_IP" >> ~/.ssh/known_hosts

    # Copy monitoring script
    - chmod +x scripts/system-check.sh

    - scp -i "$SSH_PRIVATE_KEY"
      scripts/system-check.sh
      ubuntu@$EC2_PUBLIC_IP:/tmp/system-check.sh

    # Execute monitoring script
    - |
      ssh -i "$SSH_PRIVATE_KEY" ubuntu@$EC2_PUBLIC_IP \
        'bash /tmp/system-check.sh'

    - echo "All Monitoring Checks Completed"

  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'


# ==========================================
# POST PIPELINE
# ==========================================

after_script:
  - echo "=================================="
  - echo "Institute: $INSTITUTE_NAME"
  - echo "Team: $TEAM"
  - echo "Environment: $ENV"
  - echo "Project: $PROJECT"
  - echo "GitLab CI/CD Job Completed"
  - echo "=================================="

variables.tf
variable "public_key_content" {
  description = "SSH public key content"
  type        = string
  sensitive   = true
}

variable "allowed_ssh_cidr" {
  description = "Allowed SSH client IP"
  type        = string
}

main.tf
resource "aws_key_pair" "pathnex_key" {
  key_name   = "pathnex-key"
  public_key = var.public_key_content
}

scipts/system_check.sh
#!/bin/bash

echo "=================================="
echo " PATHNEX SYSTEM MONITORING"
echo "=================================="

echo ""
echo "1. CPU CHECK"
top -bn1 | grep "Cpu(s)"

echo ""
echo "2. MEMORY CHECK"
free -h

echo ""
echo "3. DISK CHECK"
df -h

echo ""
echo "4. IP ADDRESS"
hostname -I

echo ""
echo "5. TOP PROCESSES"
ps -eo pid,comm,%cpu,%mem --sort=-%cpu | head -6

echo ""
echo "SYSTEM MONITORING COMPLETED"
echo "=================================="
