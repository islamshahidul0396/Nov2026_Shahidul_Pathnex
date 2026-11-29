# Day 27 - Copy Directory, EBS Volume, NodePort, Log Cleaner

## Ansible - Copy DIrectory Recursively

---
- name: Copy Pathnex files
  hosts: all
  become: yes

  tasks:
    - name: Copy directory
      copy:
        src: /opt/pathnex/
        dest: /backup/pathnex/
        remote_src: yes

## Terraform - EBS Volume + Attachment

provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "PathnexEC2" {
  ami               = "ami-xxxxxxxx"
  instance_type     = "t2.micro"
  availability_zone = "us-east-1a"

  tags = {
    Name = "Pathnex-EC2"
  }
}

resource "aws_ebs_volume" "PathnexVolume" {
  availability_zone = "us-east-1a"
  size              = 20
  type              = "gp3"

  tags = {
    Name = "Pathnex-Volume"
  }
}

resource "aws_volume_attachment" "PathnexAttach" {
  device_name = "/dev/sdh"
  volume_id   = aws_ebs_volume.PathnexVolume.id
  instance_id = aws_instance.PathnexEC2.id
}

## Kubernetest - NodePort Service

apiVersion: v1
kind: Service
metadata:
    name: pathnex-nodeport
spec:
    type: NodePort
    selector:
        app: pathnex
    ports:
        - port: 80
          targetPort: 80
          nodePort: 30080

## Shell Script - Clean Old Logs

#!/bin/bash

find /var/log -type f -mtime +7 -exec rm -f {} \;

echo "Old logs removed"


# Jenkins Scripted Pipeline

## Jenkins Scripted Pipeline - Complex Logic
You will learn how to **write scripted pipeline with conditional logic**.

node {
    def envName = "dev"
    env.INSTITUTE_NAME  = "Pathnex"
    env.TEAM    = "DevOps"

    stage('Checkout') {
        git url: 'https://github.com/Pathnex/sample-java-app.git'
    }

    stage('Build') {
        if (envName == "dev") {
            sh 'echo "Building $INSTITUTE_NAME app in dev environment for $TEAM"'
        } else {
            sh 'echo "Skipping build for $envName"'
        }
    }

    stage('Deploy') {
        input message: "Approve deployment for $envName?"
        sh 'echo "Deploying $INSTITUTE_NAME app to $envName for $TEAM team"'
    }
}