# oddball-code-challenge-repo-1755894183003

# Coding Challenge: DevOps Engineer

## Problem Description
Welcome to the DevOps Engineer coding challenge! In this exercise, you will demonstrate your skills in automating infrastructure, creating CI/CD pipelines, and using configuration management tools. We want to assess your ability to work with codes, identify bugs, and improve existing scripts in the context of a federal program that aims to positively impact millions of Americans' daily lives.

## Requirements
1. Identify and fix the bugs present in the provided starter code files.
2. Create a CI/CD pipeline using GitHub Actions that will:
   - Build a Docker image from the provided `Dockerfile`.
   - Push the Docker image to a container registry (you can use Docker Hub or GitHub Container Registry).
   - Deploy the Docker container to a Kubernetes cluster or ECS.
3. Write an Ansible playbook to configure a simple web server on an EC2 instance.
4. Document your code and any assumptions you made while building your solution.

## Technical Specifications
You will find three starter code files below. These files contain intentional bugs that you need to identify and fix. You can use any tools or libraries you are familiar with.

### Starter Code Files

**1. Dockerfile**
```dockerfile
# Use the official Nginx image as a base
FROM nginx:latest

# Copy the static site files to the Nginx server directory
COPY ./site /usr/share/nginx/html

# Expose port 80
EXPOSE 80

# Start Nginx
CMD ["nginx", "-g", "daemon off;"]
```

**2. CI/CD Workflow (main.yml)**
```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Build Docker Image
        run: docker build -t myapp .

      - name: Push Docker Image
        run: docker push myapp:latest

  deploy:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to Kubernetes
        run: kubectl apply -f k8s-deployment.yaml
```

**3. Ansible Playbook (setup-webserver.yml)**
```yaml
---
- name: Setup web server
  hosts: ec2
  become: yes
  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present

    - name: Start Nginx service
      service:
        name: nginx
        state: started
        enabled: yes

    - name: Copy index.html
      copy:
        src: ./index.html
        dest: /var/www/html/index.html
```

## Evaluation Criteria
- **Bug Identification and Fixes:** Ability to locate and resolve bugs in the provided code files.
- **CI/CD Implementation:** Quality and efficiency of the CI/CD pipeline created using GitHub Actions.
- **Ansible Playbook:** Correctness and efficiency of the Ansible playbook for setting up the web server.
- **Documentation:** Clarity and comprehensiveness of the documentation accompanying your solution.
- **Code Quality:** Overall quality of the code, including readability, maintainability, and adherence to best practices.

## Submission Instructions
1. Fork this repository and create a new branch for your solution.
2. Implement your fixes and enhancements in the starter code files.
3. Ensure your CI/CD pipeline works as intended.
4. Document your approach, assumptions made, and any challenges encountered in a README file.
5. Once you are done, submit a pull request to this repository with your changes and documentation. Include your name in the pull request description.

Good luck, [User's Name]! We look forward to seeing your solution.