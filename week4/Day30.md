# Day 30 - SPEED TYPING (LEVEL 3)

Rewrite all FOUR from scratch in **12 minutes**.

### Ansible

---
- name: Create Pathnex Admin User
  hosts: all
  become: yes

  tasks:
    - name: Create user pathnex-admin
      ansible.builtin.user:
        name: pathnex-admin
        state: present
        shell: /bin/bash
        create_home: yes

    - name: Create SSH directory
      ansible.builtin.file:
        path: /home/pathnex-admin/.ssh
        state: directory
        owner: pathnex-admin
        group: pathnex-admin
        mode: '0700'

    - name: Add SSH public key
      ansible.builtin.authorized_key:
        user: pathnex-admin
        state: present
        key: "{{ lookup('file', 'pathnex-admin.pub') }}"

### Terraform

terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "pathnex_ec2" {
  ami           = "ami-0c02fb55956c7d316"
  instance_type = "t2.micro"

  tags = {
    Project = "Pathnex-Training"
    Name    = "Pathnex-EC2"
  }
}

### Kubernetes:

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
        - name: pathnex-container
          image: nginx:latest
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: pathnex-service
spec:
  type: ClusterIP
  selector:
    app: pathnex
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80

### SHell:

#!/bin/bash

while true
do
    echo "================================"
    echo "       SYSTEM INFORMATION"
    echo "================================"
    echo "1) IP Address"
    echo "2) Disk Usage"
    echo "3) Memory Usage"
    echo "4) Exit"
    echo "================================"

    read -p "Enter your choice: " choice

    case $choice in
        1)
            echo "----- IP Address -----"
            ip addr show
            ;;
        2)
            echo "----- Disk Usage -----"
            df -h
            ;;
        3)
            echo "----- Memory Usage -----"
            free -h
            ;;
        4)
            echo "Exiting..."
            exit 0
            ;;
        *)
            echo "Invalid choice! Please select 1-4."
            ;;
    esac

    echo ""
done

## 5 Jenkins Pipeline
You will learn how to **automate all tasks in a Jenkins Pipeline** under real-world stages:

- Terraform/main.yaml

terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "pathnex_ec2" {
  ami           = var.ami_id
  instance_type = "t2.micro"

  tags = {
    Name        = "Pathnex-EC2"
    Project     = var.project
    Environment = var.environment
    Team        = var.team
  }
}

output "ec2_public_ip" {
  value = aws_instance.pathnex_ec2.public_ip
}

- terraform/variables.tf

variable "ami_id" {
  description = "Valid AMI ID for us-east-1"
  type        = string
}

variable "project" {
  type = string
}

variable "environment" {
  type = string
}

variable "team" {
  type = string
}

- ansible/create_user.yml

---
- name: Configure Pathnex Admin User
  hosts: all
  become: yes

  tasks:
    - name: Create Linux user
      ansible.builtin.user:
        name: pathnex-admin
        shell: /bin/bash
        create_home: yes
        state: present

    - name: Create SSH directory
      ansible.builtin.file:
        path: /home/pathnex-admin/.ssh
        state: directory
        owner: pathnex-admin
        group: pathnex-admin
        mode: '0700'

    - name: Configure SSH public key
      ansible.builtin.authorized_key:
        user: pathnex-admin
        key: "{{ lookup('file', 'pathnex-admin.pub') }}"
        state: present

- kubernetes/deployment_service.yml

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
          image: nginx:latest
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: pathnex-service
spec:
  type: ClusterIP
  selector:
    app: pathnex
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP

- scripts/system_check.sh

#!/bin/bash

while true
do
    echo "================================"
    echo "     PATHNEX SYSTEM MONITOR"
    echo "================================"
    echo "1) IP Address"
    echo "2) Disk Usage"
    echo "3) Memory Usage"
    echo "4) Exit"
    echo "================================"

    read -p "Enter your choice: " choice

    case $choice in
        1)
            echo "----- IP Address -----"
            hostname -I
            ;;
        2)
            echo "----- Disk Usage -----"
            df -h
            ;;
        3)
            echo "----- Memory Usage -----"
            free -h
            ;;
        4)
            echo "Exiting..."
            exit 0
            ;;
        *)
            echo "Invalid choice"
            ;;
    esac
done

- Jenkins Pipeline COnnecting each other:

pipeline {
    agent any

    environment {
        INSTITUTE_NAME = "Pathnex"
        TEAM           = "DevOps"
        ENV            = "prod"
        PROJECT        = "Pathnex-Training"
    }

    parameters {
        string(
            name: 'AMI_ID',
            defaultValue: '',
            description: 'Valid AWS AMI ID in us-east-1'
        )
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo "Institute: ${INSTITUTE_NAME}"
                echo "Team: ${TEAM}"
                echo "Environment: ${ENV}"
                echo "Project: ${PROJECT}"
            }
        }

        // STAGE 1: INFRASTRUCTURE
        stage('Infrastructure - Terraform') {
            steps {
                dir('terraform') {
                    sh '''
                        terraform init

                        terraform validate

                        terraform plan \
                          -var="ami_id=${AMI_ID}" \
                          -var="project=${PROJECT}" \
                          -var="environment=${ENV}" \
                          -var="team=${TEAM}" \
                          -out=tfplan

                        terraform apply -auto-approve tfplan
                    '''

                    script {
                        env.EC2_IP = sh(
                            script: 'terraform output -raw ec2_public_ip',
                            returnStdout: true
                        ).trim()
                    }

                    echo "EC2 Public IP: ${EC2_IP}"
                }
            }
        }

        // STAGE 2: APPLICATION DEPLOYMENT
        stage('App Deployment - Ansible & Kubernetes') {
            steps {
                script {
                    withCredentials([
                        sshUserPrivateKey(
                            credentialsId: 'ec2-ssh-key',
                            keyFileVariable: 'SSH_KEY',
                            usernameVariable: 'SSH_USER'
                        ),
                        file(
                            credentialsId: 'kubeconfig-prod',
                            variable: 'KUBECONFIG'
                        )
                    ]) {

                        sh '''
                            echo "Creating Pathnex admin user"

                            ansible-playbook \
                              -i "${EC2_IP}," \
                              -u "${SSH_USER}" \
                              --private-key "${SSH_KEY}" \
                              ansible/create_user.yml

                            echo "Deploying Kubernetes application"

                            kubectl apply \
                              -f kubernetes/deployment-service.yaml

                            echo "Checking Kubernetes resources"

                            kubectl get deployments
                            kubectl get pods
                            kubectl get services
                        '''
                    }
                }
            }
        }

        // STAGE 3: MONITORING
        stage('Monitoring Checks - Shell') {
            steps {
                sh '''
                    chmod +x scripts/system_info.sh

                    echo "Starting system monitoring"

                    printf "1\\n2\\n3\\n4\\n" | \
                      ./scripts/system_info.sh
                '''
            }
        }
    }

    post {
        success {
            echo """
            =================================
            ${INSTITUTE_NAME} PIPELINE SUCCESS
            Team: ${TEAM}
            Environment: ${ENV}
            Project: ${PROJECT}
            EC2 IP: ${EC2_IP}
            =================================
            """
        }

        failure {
            echo "${INSTITUTE_NAME} ${TEAM} pipeline failed!"
        }

        always {
            echo "Pipeline execution completed."
        }
    }
}

## GitLab CI
You will learn how to **combine all tasks in a GitLab CI pipeline**:

- terraform/main.tf

terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "pathnex_ec2" {
  ami           = var.ami_id
  instance_type = "t2.micro"

  tags = {
    Name        = "Pathnex-EC2"
    Project     = var.project
    Environment = var.environment
    Team        = var.team
  }
}

output "ec2_public_ip" {
  value = aws_instance.pathnex_ec2.public_ip
}

- terraform/variables.tf

variable "ami_id" {
  type = string
}

variable "project" {
  type = string
}

variable "environment" {
  type = string
}

variable "team" {
  type = string
}

- ansible/create_user.yml

---
- name: Create Pathnex Admin User
  hosts: all
  become: yes

  tasks:
    - name: Create Linux user
      ansible.builtin.user:
        name: pathnex-admin
        shell: /bin/bash
        create_home: yes
        state: present

    - name: Create SSH directory
      ansible.builtin.file:
        path: /home/pathnex-admin/.ssh
        state: directory
        owner: pathnex-admin
        group: pathnex-admin
        mode: '0700'

    - name: Configure SSH public key
      ansible.builtin.authorized_key:
        user: pathnex-admin
        key: "{{ lookup('file', 'pathnex-admin.pub') }}"
        state: present

- kubernetes/deployment_service.yml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: pathnex-deployment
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
          image: nginx:latest
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: pathnex-service
spec:
  type: ClusterIP
  selector:
    app: pathnex
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP

- scipts/system_checks.sh

#!/bin/bash

while true
do
    echo "================================"
    echo "    PATHNEX SYSTEM MONITOR"
    echo "================================"
    echo "1) IP Address"
    echo "2) Disk Usage"
    echo "3) Memory Usage"
    echo "4) Exit"
    echo "================================"

    read -p "Enter your choice: " choice

    case "$choice" in
        1)
            echo "----- IP Address -----"
            hostname -I
            ;;
        2)
            echo "----- Disk Usage -----"
            df -h
            ;;
        3)
            echo "----- Memory Usage -----"
            free -h
            ;;
        4)
            echo "Exiting..."
            exit 0
            ;;
        *)
            echo "Invalid choice. Select 1-4."
            ;;
    esac
done

- .gitlab-ci.yml

stages:
  - infrastructure
  - app_deployment
  - monitoring_checks

variables:
  INSTITUTE_NAME: "Pathnex"
  TEAM: "DevOps"
  ENV: "prod"
  PROJECT: "Pathnex-Training"
  AWS_DEFAULT_REGION: "us-east-1"
  TF_IN_AUTOMATION: "true"

# =====================================
# STAGE 1: INFRASTRUCTURE
# =====================================

infrastructure:
  stage: infrastructure

  image:
    name: hashicorp/terraform:1.9
    entrypoint: [""]

  script:
    - echo "Institute: $INSTITUTE_NAME"
    - echo "Team: $TEAM"
    - echo "Environment: $ENV"
    - echo "Project: $PROJECT"

    - cd terraform

    - terraform init

    - terraform validate

    - terraform plan
      -var="ami_id=$AMI_ID"
      -var="project=$PROJECT"
      -var="environment=$ENV"
      -var="team=$TEAM"
      -out=tfplan

    - terraform apply -auto-approve tfplan

    - terraform output -raw ec2_public_ip > ../ec2_ip.txt

    - echo "EC2_IP=$(cat ../ec2_ip.txt)" > ../build.env

  artifacts:
    reports:
      dotenv: build.env
    paths:
      - terraform/
    expire_in: 1 day

# =====================================
# STAGE 2: APP DEPLOYMENT
# =====================================

app_deployment:
  stage: app_deployment

  image: alpine:3.20

  needs:
    - job: infrastructure
      artifacts: true

  before_script:
    - apk add --no-cache python3 py3-pip ansible openssh-client kubectl
    - chmod 600 "$SSH_PRIVATE_KEY"

  script:
    - echo "Starting $INSTITUTE_NAME application deployment"
    - echo "Project: $PROJECT"

    # Configure SSH
    - mkdir -p ~/.ssh
    - cp "$SSH_PRIVATE_KEY" ~/.ssh/id_rsa
    - chmod 600 ~/.ssh/id_rsa
    - ssh-keyscan -H "$EC2_IP" >> ~/.ssh/known_hosts

    # Ansible user creation and SSH setup
    - >
      ansible-playbook
      -i "${EC2_IP},"
      -u "$SSH_USER"
      --private-key ~/.ssh/id_rsa
      ansible/create_user.yml

    # Kubernetes deployment
    - export KUBECONFIG="$KUBECONFIG"
    - kubectl apply -f kubernetes/deployment-service.yaml
    - kubectl rollout status deployment/pathnex-deployment --timeout=180s
    - kubectl get pods
    - kubectl get services

    - echo "Application deployment completed"

# =====================================
# STAGE 3: MONITORING CHECKS
# =====================================

monitoring_checks:
  stage: monitoring_checks

  image: alpine:3.20

  before_script:
    - apk add --no-cache bash iproute2 coreutils procps

  script:
    - echo "Institute: $INSTITUTE_NAME"
    - echo "Team: $TEAM"
    - echo "Environment: $ENV"
    - echo "Project: $PROJECT"

    - chmod +x scripts/system_info.sh

    # Execute all three monitoring options
    - printf "1\n2\n3\n4\n" | bash scripts/system_info.sh

    - echo "Monitoring checks completed"

# =====================================
# POST-PIPELINE
# =====================================

after_script:
  - echo "Pathnex DevOps pipeline execution finished"

