# CI/CD with Jenkins using Maven – Spring PetClinic

This repository captures my learning from the Coursera course  
**“Implementing CI/CD with Jenkins – Creating Pipeline as Code”**,  
using **Spring PetClinic** as a sample Java application.

The project focuses on building **CI/CD pipelines using Jenkins and Maven** with a **Pipeline as Code** approach.

---

## What is Jenkins?

**Jenkins** is an open-source automation server used for **Continuous Integration and Continuous Delivery (CI/CD)**.

It automates:
- Building applications  
- Running tests  
- Packaging artifacts  
- Triggering deployments  

This results in faster feedback, fewer manual errors, and consistent delivery.

---

## Jenkins Nodes

A **node** is a machine that runs Jenkins jobs.

- **Controller Node** – Manages UI, jobs, and scheduling  
- **Agent Nodes** – Execute builds and tests  

Jenkins supports multiple nodes for scalable and distributed builds.

---

## What is Maven?

**Maven** is a build and dependency management tool for Java projects.

It handles:
- Dependency management  
- Compilation  
- Testing  
- Packaging (JAR/WAR)

In this project, Maven builds the Spring PetClinic application.

---

## Why Jenkins + Maven?

Jenkins integrates with Maven to:
- Automatically build Java projects  
- Run tests on every code change  
- Detect failures early  

This ensures reliable builds, continuous feedback, and improved code quality.

---

## Pipeline as Code

Instead of configuring jobs through the UI, Jenkins pipelines are defined using a **Jenkinsfile**.

Benefits:
- Version-controlled pipelines  
- Reproducibility  
- Easier maintenance and collaboration  

---

## Jenkins Pipelines

### Scripted Pipeline
- Written in Groovy  
- Highly flexible  
- Suitable for complex workflows  

### Declarative Pipeline
- Structured and readable  
- Easier to maintain  
- Recommended for most CI/CD use cases  

---

## Jenkins Triggers

Triggers define **when pipelines run automatically**.

Used triggers:
- SCM polling  
- Webhooks  
- Manual triggers  

They enable true CI/CD by eliminating manual execution.

---

## Jenkins Views

**Views** organize jobs visually by:
- Project  
- Environment (dev, test, prod)  
- Pipeline type  

This improves dashboard clarity and monitoring.

Key Learnings

Jenkins architecture and node management

Maven integration with Jenkins

Scripted vs Declarative pipelines

Pipeline as Code using Jenkinsfile

Automated triggers and job organization

Why This Project Matters

This setup mirrors real-world enterprise CI/CD systems where:

Jenkins automates delivery pipelines

Maven ensures consistent Java builds

Pipelines are version-controlled

Builds scale across multiple machines
