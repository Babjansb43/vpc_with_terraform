# AWS Network Infrastructure with Terraform

This repository contains Terraform code to provision a complete AWS networking setup, including:

* Virtual Private Cloud (VPC)
* Public and Private Subnets
* Internet Gateway
* NAT Gateway
* Route Tables and Route Associations

The infrastructure is designed following AWS best practices for secure and scalable cloud environments.

---

## Architecture Overview

The Terraform configuration creates:

* A custom VPC with configurable CIDR block
* Multiple public subnets across Availability Zones
* Multiple private subnets across Availability Zones
* An Internet Gateway for public internet access
* A NAT Gateway to allow outbound internet access from private subnets
* Public and private route tables
* Route table associations for all subnets

---

## Resources Created

### VPC

Creates an isolated virtual network environment in AWS.

### Public Subnets

Used for resources that require direct internet access, such as:

* Load Balancers
* Bastion Hosts
* Public-facing services

### Private Subnets

Used for internal resources such as:

* Application Servers
* Databases
* Internal Services

### Internet Gateway

Enables communication between public subnets and the internet.

### NAT Gateway

Allows instances in private subnets to access the internet for updates and package installations without exposing them publicly.

### Route Tables

Configures traffic routing:

* Public route table routes internet traffic through the Internet Gateway
* Private route table routes outbound traffic through the NAT Gateway

---

## Prerequisites

Before using this project, ensure you have:

* AWS Account
* Terraform installed (>= 1.x)
* AWS CLI configured
* Appropriate IAM permissions

---

## Usage

### Initialize Terraform

```bash
terraform init
```

### Validate Configuration

```bash
terraform validate
```

### Preview Changes

```bash
terraform plan
```

### Apply Infrastructure

```bash
terraform apply
```

### Destroy Infrastructure

```bash
terraform destroy
```

---

## Project Structure

```text
.
├── main.tf
├── variables.tf
├── outputs.tf
├── provider.tf
└── README.md
```

---

## Variables

Example variables used in the project:

```hcl
vpc_cidr           = "10.0.0.0/16"
public_subnets     = ["10.0.1.0/24", "10.0.2.0/24"]
private_subnets    = ["10.0.11.0/24", "10.0.12.0/24"]
availability_zones = ["ap-south-1a", "ap-south-1b"]
```

---

## Outputs

The project can output useful resource information such as:

* VPC ID
* Public Subnet IDs
* Private Subnet IDs
* NAT Gateway ID
* Route Table IDs

---

## Security Best Practices

* Private resources are deployed in private subnets
* NAT Gateway is used instead of assigning public IPs to private instances
* Route tables are separated for public and private traffic management

---

## Future Enhancements

Possible improvements:

* Add Network ACLs
* Add Security Groups
* Enable VPC Flow Logs
* Multi-NAT Gateway support
* Terraform modules for reusable architecture

---

## Author

Terraform AWS Networking Infrastructure for DevOps and Cloud Automation Projects.
