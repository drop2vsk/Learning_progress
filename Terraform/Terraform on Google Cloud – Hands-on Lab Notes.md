# Terraform on Google Cloud – Lab Notes

## Overview

This lab covered the fundamentals of managing Google Cloud infrastructure using Terraform, including:

* Creating a modular Terraform project
* Importing existing infrastructure
* Configuring a remote backend
* Updating and destroying infrastructure
* Using Terraform Registry modules
* Creating networking resources
* Configuring firewall rules

---

# Task 1 – Create the Configuration Files

## Directory Structure

```text
.
├── main.tf
├── variables.tf
└── modules
    ├── instances
    │   ├── instances.tf
    │   ├── variables.tf
    │   └── outputs.tf
    └── storage
        ├── storage.tf
        ├── variables.tf
        └── outputs.tf
```

## Root Variables

Created the following variables in:

* `variables.tf`
* `modules/instances/variables.tf`
* `modules/storage/variables.tf`

```hcl
variable "project_id" {
  default = "YOUR_PROJECT_ID"
}

variable "region" {
  default = "us-west1"
}

variable "zone" {
  default = "us-west1-b"
}
```

## Configure Provider

```hcl
terraform {
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~>5.0"
    }
  }
}

provider "google" {
  project = var.project_id
  region  = var.region
  zone    = var.zone
}
```

Initialize Terraform:

```bash
terraform init
```

---

# Task 2 – Import Existing Infrastructure

## Add Instances Module

```hcl
module "instances" {
  source     = "./modules/instances"
  project_id = var.project_id
  region     = var.region
  zone       = var.zone
}
```

Reinitialize:

```bash
terraform init
```

## Create Resource Configurations

Created Terraform resources for:

* tf-instance-1
* tf-instance-2

Minimum required attributes:

* name
* machine_type
* boot_disk
* network_interface
* metadata_startup_script
* allow_stopping_for_update

Example:

```hcl
metadata_startup_script = <<-EOT
#!/bin/bash
EOT

allow_stopping_for_update = true
```

## Import Existing VMs

```bash
terraform import module.instances.google_compute_instance.tf-instance-1 \
projects/PROJECT_ID/zones/us-west1-b/instances/tf-instance-1

terraform import module.instances.google_compute_instance.tf-instance-2 \
projects/PROJECT_ID/zones/us-west1-b/instances/tf-instance-2
```

Verify:

```bash
terraform state list
```

Apply:

```bash
terraform apply
```

---

# Task 3 – Configure Remote Backend

## Create Storage Bucket

Inside `modules/storage/storage.tf`

```hcl
resource "google_storage_bucket" "bucket" {
  name                        = "tf-bucket-531358"
  location                    = "US"
  force_destroy               = true
  uniform_bucket_level_access = true
}
```

## Add Storage Module

```hcl
module "storage" {
  source     = "./modules/storage"
  project_id = var.project_id
  region     = var.region
  zone       = var.zone
}
```

Apply:

```bash
terraform apply
```

## Configure Backend

```hcl
terraform {
  backend "gcs" {
    bucket = "tf-bucket-531358"
    prefix = "terraform/state"
  }

  required_providers {
    google = {
      source = "hashicorp/google"
    }
  }
}
```

Migrate state:

```bash
terraform init
```

When prompted:

```
Do you want to copy existing state?

yes
```

---

# Task 4 – Modify Infrastructure

Updated:

* tf-instance-1 → e2-standard-2
* tf-instance-2 → e2-standard-2

Added:

* tf-instance-398303

All three instances used:

```text
machine_type = "e2-standard-2"
```

Run:

```bash
terraform plan
terraform apply
```

Expected:

```
2 resources updated
1 resource created
```

---

# Task 5 – Destroy Resources

Removed the third VM from the configuration:

```
tf-instance-398303
```

Run:

```bash
terraform init
terraform plan
terraform apply
```

Expected:

```
Plan:
0 to add
0 to change
1 to destroy
```

Terraform automatically destroyed the removed resource.

---

# Task 6 – Use a Terraform Registry Module

Used the official Google Network module.

```hcl
module "vpc" {
  source  = "terraform-google-modules/network/google"
  version = "10.0.0"

  project_id   = var.project_id
  network_name = "tf-vpc-091159"
  routing_mode = "GLOBAL"

  subnets = [
    {
      subnet_name   = "subnet-01"
      subnet_ip     = "10.10.10.0/24"
      subnet_region = "us-west1"
    },
    {
      subnet_name   = "subnet-02"
      subnet_ip     = "10.10.20.0/24"
      subnet_region = "us-west1"
    }
  ]
}
```

Initialize:

```bash
terraform init
```

Apply:

```bash
terraform apply
```

Updated VM networking:

```
tf-instance-1 → subnet-01
tf-instance-2 → subnet-02
```

---

# Task 7 – Configure Firewall

Created:

```hcl
resource "google_compute_firewall" "tf-firewall" {
  name    = "tf-firewall"
  network = "projects/${var.project_id}/global/networks/tf-vpc-091159"

  allow {
    protocol = "tcp"
    ports    = ["80"]
  }

  source_ranges = ["0.0.0.0/0"]
}
```

Apply:

```bash
terraform apply
```

Firewall configuration:

* Network: tf-vpc-091159
* Direction: Ingress
* Protocol: TCP
* Port: 80
* Source: 0.0.0.0/0

---

# Common Terraform Commands Used

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform import
terraform state list
terraform state show
terraform destroy
```

---

# Concepts Learned

* Infrastructure as Code (IaC)
* Terraform Providers
* Variables
* Modules
* Outputs
* Resource Configuration
* Terraform State
* Remote Backend (Google Cloud Storage)
* Importing Existing Infrastructure
* Terraform Registry Modules
* VPC Networks
* Subnets
* Firewall Rules
* Infrastructure Lifecycle Management

---

# Outcome

By completing this lab, I gained hands-on experience with building, importing, modifying, and managing Google Cloud infrastructure using Terraform. The exercises reinforced best practices around modular design, remote state management, infrastructure updates, and reusable Terraform modules—skills that are directly applicable to real-world DevOps and Cloud Engineering workflows.

> Completed as part of the **Google Cloud Skills Boost – Arcade** program.


# Terraform Workflow – End-to-End Flow

Terraform follows a declarative workflow where you define the desired infrastructure in code, preview the changes, and then apply them. Terraform keeps track of the infrastructure using a **state file**, allowing it to determine what needs to be created, updated, or destroyed.

---

# Terraform Workflow

```text
                   Write Terraform Configuration
                           (*.tf files)
                                  │
                                  ▼
                         terraform fmt
                    (Format the configuration)
                                  │
                                  ▼
                      terraform validate
                  (Validate syntax & references)
                                  │
                                  ▼
                         terraform init
       (Initialize backend, providers, and modules)
                                  │
                                  ▼
                         terraform plan
             (Preview infrastructure changes)
                                  │
                                  ▼
                        terraform apply
      (Create or update cloud infrastructure)
                                  │
                                  ▼
                      terraform.tfstate
          (Stores infrastructure state locally/remotely)
                                  │
          ┌───────────────────────┼───────────────────────┐
          │                       │                       │
          ▼                       ▼                       ▼
 terraform import        Modify Configuration    terraform destroy
 (Import existing         (.tf files)            Remove resources
 infrastructure)                │
                                ▼
                        terraform plan
                                │
                                ▼
                        terraform apply
```

---

# Step 1 – Write Configuration

Create Terraform configuration files.

Typical project structure:

```text
.
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
└── modules/
    ├── instances/
    ├── network/
    └── storage/
```

Resources can include:

* Compute Engine
* VPC Networks
* Storage Buckets
* Firewalls
* Databases
* IAM Policies

---

# Step 2 – Format the Code

```bash
terraform fmt
```

Formats Terraform code according to HashiCorp's recommended style.

---

# Step 3 – Validate Configuration

```bash
terraform validate
```

Checks:

* Syntax
* Required arguments
* Invalid references
* Configuration errors

---

# Step 4 – Initialize Terraform

```bash
terraform init
```

Downloads:

* Providers
* Registry Modules
* Backend configuration

Creates:

```text
.terraform/
terraform.lock.hcl
```

Run this command whenever:

* Starting a new project
* Adding a new provider
* Adding a new module
* Changing the backend

---

# Step 5 – Review the Execution Plan

```bash
terraform plan
```

Shows the actions Terraform will perform without making changes.

Example:

```text
Plan:
  2 to add
  1 to change
  0 to destroy
```

---

# Step 6 – Apply Changes

```bash
terraform apply
```

Terraform creates or updates infrastructure to match the configuration.

Example:

* Create a VM
* Update a firewall
* Modify a machine type
* Create a storage bucket

---

# Step 7 – State Management

Terraform stores infrastructure information in a state file.

Local state:

```text
terraform.tfstate
```

Remote state:

* Google Cloud Storage (GCS)
* Amazon S3
* Azure Storage
* Terraform Cloud

Useful commands:

```bash
terraform state list
terraform state show
terraform state mv
terraform state rm
```

---

# Step 8 – Import Existing Infrastructure

If resources already exist, import them into Terraform.

```bash
terraform import RESOURCE_ADDRESS RESOURCE_ID
```

Example:

```bash
terraform import module.instances.google_compute_instance.tf-instance-1 \
projects/my-project/zones/us-west1-b/instances/tf-instance-1
```

After importing:

* Terraform manages the existing resource.
* No new resource is created.

---

# Step 9 – Modify Infrastructure

Update the Terraform configuration.

Examples:

* Change VM machine type
* Add a subnet
* Update firewall rules
* Create a new storage bucket

Preview the changes:

```bash
terraform plan
```

Apply them:

```bash
terraform apply
```

Terraform compares:

```text
Terraform Configuration
        │
        ▼
Terraform State
        │
        ▼
Actual Cloud Infrastructure
```

and updates only what has changed.

---

# Step 10 – Destroy Infrastructure

Destroy a specific resource by removing it from the configuration and running:

```bash
terraform apply
```

Or destroy all managed resources:

```bash
terraform destroy
```

---

# Terraform Architecture

```text
                    Terraform Configuration
                           (*.tf files)
                                 │
                                 ▼
                         terraform init
                                 │
        ┌────────────────────────┴────────────────────────┐
        ▼                                                 ▼
  Terraform Providers                            Registry Modules
(Google, AWS, Azure, etc.)                 (VPC, IAM, Kubernetes, etc.)
        │                                                 │
        └────────────────────────┬────────────────────────┘
                                 ▼
                          terraform plan
                                 │
                                 ▼
                          terraform apply
                                 │
                                 ▼
                     Cloud Infrastructure
      (VMs, Networks, Buckets, Firewalls, Databases...)
                                 │
                                 ▼
                        Terraform State
                  (Local or Remote Backend)
```

---

# Common Terraform Commands

| Command                | Description               |
| ---------------------- | ------------------------- |
| `terraform init`       | Initialize the project    |
| `terraform fmt`        | Format Terraform files    |
| `terraform validate`   | Validate configuration    |
| `terraform plan`       | Preview changes           |
| `terraform apply`      | Apply changes             |
| `terraform destroy`    | Destroy managed resources |
| `terraform import`     | Import existing resources |
| `terraform state list` | List resources in state   |
| `terraform state show` | Show resource details     |
| `terraform output`     | Display output values     |

---

# Terraform Lifecycle Summary

```text
Write Code
    │
    ▼
terraform fmt
    │
    ▼
terraform validate
    │
    ▼
terraform init
    │
    ▼
terraform plan
    │
    ▼
terraform apply
    │
    ▼
Infrastructure Created
    │
    ▼
terraform.tfstate
    │
    ▼
Modify Configuration
    │
    ▼
terraform plan
    │
    ▼
terraform apply
    │
    ▼
Updated Infrastructure
    │
    ▼
terraform destroy
```

---

# Key Concepts

* **Provider** – Connects Terraform to a cloud platform (Google Cloud, AWS, Azure).
* **Resource** – Represents a cloud resource such as a VM, VPC, or bucket.
* **Module** – A reusable collection of Terraform resources.
* **Variable** – Allows parameterizing configurations.
* **Output** – Exposes values from your configuration.
* **State** – Tracks the mapping between Terraform configuration and real infrastructure.
* **Backend** – Determines where Terraform stores its state (local or remote).
* **Registry Module** – Prebuilt, reusable Terraform modules published by the community or vendors.
* **Import** – Brings existing infrastructure under Terraform management.
* **Plan** – Shows proposed changes before they are applied.
* **Apply** – Creates or updates infrastructure to match the desired state.
* **Destroy** – Removes infrastructure managed by Terraform.

---

## Conclusion

Terraform enables you to manage infrastructure using code by defining the desired state, validating the configuration, planning changes, applying them safely, and maintaining state over time. This workflow provides a consistent, repeatable, and version-controlled approach to provisioning and managing cloud infrastructure.

