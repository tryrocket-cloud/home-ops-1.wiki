Welcome to the home-ops wiki!


## Table of Contents

1. [Project Overview](#project-overview)
2. [Getting Started](#getting-started)
    - [Installation](#installation)
    - [Repository Setup](#repository-setup)
    - [Bootstrap GitHub Repository](#bootstrap-github-repository)
3. [Infrastructure](#infrastructure)
    - [Talos Linux Setup](#talos-linux-setup)
    - [ArgoCD Setup](#argocd-setup)
    - [Longhorn Setup](#longhorn-setup)
4. [Kubernetes Dependencies](#kubernetes-dependencies)
    - [cert-manager](#cert-manager)
    - [Vault](#vault)
    - [External DNS](#external-dns)
5. [Continuous Integration/Continuous Deployment (CI/CD)](#ci-cd)
    - [GitHub Actions](#github-actions)
    - [Renovate Bot](#renovate-bot)
    - [release-please](#release-please)
6. [Maintenance](#maintenance)
7. [Backup](#backup)

---

## Project Overview

The Home-Ops project is designed to automate the deployment and management of homelab environments using Talos Linux, ArgoCD, Longhorn, and other Kubernetes-related dependencies.

[Read the full project overview here](Project-Overview.md)

## Getting Started

### Installation
Detailed instructions on how to install and configure your homelab environment.

### Repository Setup
Steps to set up the repository and bootstrap the necessary tools and infrastructure.

### Bootstrap GitHub Repository
How to use the Terraform script to create the GitHub repository and configure automation.

[Go to the Getting Started Guide](Getting-Started.md)

## Infrastructure

### Talos Linux Setup
Setting up Talos Linux on your nodes.

### ArgoCD Setup
How to install and configure ArgoCD for GitOps-based cluster management.

### Longhorn Setup
Guide to installing Longhorn for persistent storage.

[Go to the Infrastructure Setup Guide](Infrastructure-Setup.md)

## Kubernetes Dependencies

### cert-manager
Setting up cert-manager for managing certificates.

### Vault
How to set up Vault for managing secrets.

### External DNS
Configure external DNS for your Kubernetes clusters.

[Go to Kubernetes Dependencies](Kubernetes-Dependencies.md)

## CI/CD

### GitHub Actions
Automate your repository tasks with GitHub Actions.

### Renovate Bot
Use Renovate Bot for automatic dependency updates.

### release-please
Automate versioning and releases with release-please.

[Go to CI/CD Guide](CI-CD.md)

## Maintenance
Regular maintenance tasks for keeping your homelab healthy.

[Go to Maintenance Guide](Maintenance.md)

## Contributing
Information on how to contribute to the project.

[Go to Contributing Guide](Contributing.md)

2. Project Overview (Project-Overview.md)

This page gives a high-level description of the project's purpose and features.

markdown

# Project Overview

The **Home-Ops** project provides a complete, automated setup for managing a homelab environment using modern tools like Talos Linux, Kubernetes, ArgoCD, Longhorn, and various other cloud-native tools.

## Key Features
- **Talos Linux Clusters**: Secure and minimalistic Linux for Kubernetes clusters.
- **GitOps-based Management**: Using ArgoCD to automate Kubernetes cluster operations.
- **Persistent Storage**: Longhorn for high-performance, distributed block storage.
- **Kubernetes Dependencies**: cert-manager, Vault, and External DNS.
- **CI/CD Integration**: Automated workflows using GitHub Actions, Renovate Bot, and release-please.

[Back to Home](Home.md)

3. Getting Started (Getting-Started.md)

This guide includes installation steps, repository setup, and bootstrapping the GitHub repository.

markdown

# Getting Started

## Installation

1. Clone the repository:
    ```bash
    git clone https://github.com/your-username/home-ops.git
    cd home-ops
    ```

2. Set up Terraform for bootstrapping your infrastructure.

3. Follow the steps in [Bootstrap GitHub Repository](#bootstrap-github-repository) to initialize your project.

## Repository Setup

How to set up and configure the GitHub repository.

## Bootstrap GitHub Repository

Detailed instructions for using Terraform to bootstrap the repository and configure the necessary GitHub actions, labels, and milestones.

[Back to Home](Home.md)