# EC2 Website Deployment Guide

## Overview
The frontend is developed using HTML, CSS, JavaScript, and Bootstrap. Docker is used to containerize the application, and the project is hosted on an EC2 instance.

## Video Tutorial

[Youtube Video](https://github.com/nithishkumar16/SmartLensAI_Part2/wiki)

## Table of Contents
- [Source Code](#source-code)
- [Docker Commands](#docker-commands)
- [EC2 Setup](#ec2-setup)
- [Accessing the Hosted Website](#accessing-the-hosted-website)
- [Special Issue 1](#special-issue-1)
- [Special Issue 2](#special-issue-2)

---

## Source Code

### **Part 1: Static Website**
The frontend is built using HTML, CSS, JavaScript, and Bootstrap. It includes the following key pages:
- Home Page
- Contact Page
- About Page
- Pricing Page
### Screenshot of Code:
<img width="800" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/9f9a140c-68f7-499d-9d20-3534c00327ea">

---

## Docker Commands
Steps to Set Up and Run the Application

1. **Build Docker Image:**

   ```bash
   docker build -t indraneel123456/food-recognition-frontend:latest 

2. **Tag Docker Image:**
   ```bash
   docker build -t indraneel123456/food-recognition-frontend:latest 

3. **Create a Remote DockerHub Repository:**

   ```bash
   docker build -t indraneel123456/food-recognition-frontend:latest 

4. **Push Docker Image to DockerHub:**
   ```bash
   docker build -t indraneel123456/food-recognition-frontend:latest 

5. **Pull Docker Image:**

   ```bash
   docker build -t indraneel123456/food-recognition-frontend:latest 

6. **Run Docker Container:**
   ```bash
   docker build -t indraneel123456/food-recognition-frontend:latest 

### Screenshots:
- **Docker Hub Commands**  
- **Docker Hub Repositories**  
- **Docker Hub Tag Information**  


  
---

## EC2 Setup
Follow these steps to set up and configure your EC2 instance for running Docker containers:

# Login to EC2 instance
ssh -i "project1_part_2.pem" ec2-user@ec2-3-131-213-236.us-east-2.compute.amazonaws.com

# Update EC2 System
sudo yum update -y

# Install Docker
sudo amazon-linux-extras install docker

# Start Docker Service
sudo service docker start

# Add EC2 user to Docker group
sudo usermod -aG docker ec2-user