# Day 28 - Debug Day

Fix these intentionally broken files:

## Ansible - Broken 

---
- name: Install and start nginx
  hosts: all
  become: yes

  tasks:
    - name: Install Nginx
      ansible.builtin.yum:
        name: nginx
        state: present

    - name: Start and enable Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: yes


## Terraform - Broken 

resource "aws_s3_bucket" "PathnexBucket" {
  bucket = "pathnex-bucket"
}

resource "aws_s3_bucket_public_access_block" "PathnexPublicAccess" {
  bucket = aws_s3_bucket.PathnexBucket.id

  block_public_acls       = false
  ignore_public_acls      = false
  block_public_policy     = false
  restrict_public_buckets = false
}

## Kubernetes - Broken

apiVersion: v1
kind: Pod

metadata:
  name: brokenpod

spec:
  containers:
    - name: app
      image: nginx:latest
      ports:
        - containerPort: 80


# Rollback Strategies
## Jenkins Pipeline - Automatic Rollback
You will learn how to **rollback automatically if deployment fails**.

pipeline {
    agent any

    environment {
        INSTITUTE_NAME = "Pathnex"
        TEAM = "DevOps"
        ENV = "prod"
    }

    stages {
        stage('Deploy') {
            steps {
                script {
                    try {
                        sh '''
                            echo "Deploying $INSTITUTE_NAME app in $ENV"
                            ./deploy.sh
                        '''

                    } catch (Exception e) {

                        echo "Deployment failed. Starting rollback..."

                        sh '''
                            echo "Rolling back application..."
                            ./rollback.sh
                        '''

                        currentBuild.result = 'FAILURE'

                        throw e
                    }
                }
            }
        }
    }
}
## GitLab CI - Rollback Strategy 
You will elarn how to **simulate rollback in GitLab CI with tags**.

stages:
  - deploy

variables:
  INSTITUTE_NAME: "Pathnex"
  TEAM: "DevOps"
  ENV: "prod"

deploy:
  stage: deploy
  image: alpine:latest

  script:
    - echo "Deploying $INSTITUTE_NAME to $ENV"
    - ./deploy.sh

  after_script:
    - |
      if [ "$CI_JOB_STATUS" = "failed" ]; then
        echo "Deployment failed. Rolling back..."
        kubectl rollout undo deployment/pathnex-deployment
      fi