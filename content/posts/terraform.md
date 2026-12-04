---
title: "Terraform: How I Stopped Clicking Around in AWS"
description: "Terraform basics on AWS: providers, resources, variables, state, outputs, and a first server you can create and destroy."
author: "Saad"
date: 2025-12-14
tags: ["terraform", "iac", "aws", "cloud", "automation"]
categories: ["DevOps"]
---
## What Terraform Is (For Me)

Terraform is how I describe cloud stuff in code instead of clicking through the AWS console. I write what I want in `.tf` files, run `terraform apply`, and it gets created. Same result every time.

## Why Use Terraform?

- **No More Manual Clicking**: Automate infrastructure setup instead of clicking through AWS
- **Easy Updates**: Change your code and run `terraform apply` to update everything
- **Backup Your Infrastructure**: Keep your setup in version control (like Git)
- **Reuse Everywhere**: Run the same setup in dev, staging, and production without changes
- **Preview Changes**: See exactly what will be created, changed, or deleted before it happens (`terraform plan`)
- **Work with Multiple Clouds**: Manage AWS, Azure, and Google Cloud from one tool

## Basic Concepts (Made Simple)

### Providers
A **provider** tells Terraform which cloud service to use. Think of it as picking AWS, Google Cloud, or Azure before you start building.

```hcl
provider "aws" {
  region = "us-east-1"
}
```

That's it! Now Terraform knows: "I'm using AWS, in the us-east-1 region."

### Resources
A **resource** is something you want to create—a server, a database, a network, etc.

```hcl
resource "aws_instance" "my_server" {
  ami           = "ami-xxxxxxxxxxxxxxxxx"  # The OS image to use
  instance_type = "t3.micro"               # The size (small, medium, large)

  tags = {
    Name = "MyWebServer"
  }
}
```

In plain English: "Create an AWS EC2 server called 'my_server' using this image and size it as 't3.micro'."

AMI IDs are different in every region, so a hardcoded ID from someone else's example usually fails. The Getting Started section below shows how to look up the latest image automatically.

### Variables
**Variables** make your code reusable. Instead of hardcoding values, you define them once and reuse them.

```hcl
variable "server_count" {
  description = "How many servers do you want?"
  type        = number
  default     = 1
}

resource "aws_instance" "servers" {
  count         = var.server_count
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = "t3.micro"
}
```

Now if you change `server_count` to 3, Terraform creates 3 servers instead of 1.

## Common Commands (What They Actually Do)

```bash
terraform init      # Download necessary files (run this first!)
terraform plan      # Show what will happen (no changes yet)
terraform apply     # Actually create/change the resources
terraform destroy   # Delete all the resources (be careful!)
terraform show      # Display current infrastructure state
```

**Example workflow:**
```bash
$ terraform init      # Set up
$ terraform plan      # Preview: "Will create 1 server, 1 database"
$ terraform apply     # Do it: "Server and database created!"
$ terraform destroy   # Clean up: "All resources deleted"
```

## State Management (What's This `.tfstate` File?)

Terraform keeps a file called `terraform.tfstate` that tracks what resources exist. It's like a shopping list of everything Terraform created.

**Keep state files safe:**
- Don't lose them (Terraform won't know what resources exist)
- Don't commit them to Git (they contain sensitive data)
- Back them up to AWS S3 or similar storage

**Simple example - S3 backend:**
```hcl
terraform {
  backend "s3" {
    bucket = "my-terraform-state"
    key    = "prod/terraform.tfstate"
    region = "us-east-1"
  }
}
```

This tells Terraform: "Save my state file to this S3 bucket instead of locally."

The bucket must already exist before you run `terraform init`. Terraform will not create it for you.

## Working with Docker and Terraform

One of my favorite use cases is combining Terraform with Docker. Here's a real-world example: I want to launch a server on AWS and automatically run my app in a Docker container.

**Step 1: Create a Docker image registry (ECR)**
```hcl
resource "aws_ecr_repository" "my_app" {
  name = "my-awesome-app"
}
```

This creates a private Docker registry on AWS where you can store your Docker images.

**Step 2: Launch a server with Docker installed**
```hcl
resource "aws_instance" "web_server" {
  ami           = data.aws_ami.amazon_linux.id  # Amazon Linux (see Getting Started below)
  instance_type = "t3.small"

  # Run these commands when the server starts
  user_data = <<-EOF
              #!/bin/bash
              sudo yum update -y
              sudo yum install -y docker
              sudo systemctl enable --now docker
              sudo usermod -aG docker ec2-user
              EOF

  tags = {
    Name = "MyWebServer"
  }
}
```

**What's happening:**
1. Terraform creates an EC2 server
2. When it boots up, it automatically installs Docker
3. You can then push your Docker images and run them

> [!IMPORTANT]
> To SSH in and pull from ECR, this server also needs a `key_name` (an EC2 key pair), a security group that allows ports 22 and 80, and an IAM instance profile with ECR read access. They are left out here to keep the example short.

**Example: Running your Docker app**
```bash
# Build and push your app to AWS (log in to ECR first)
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 123456789.dkr.ecr.us-east-1.amazonaws.com
docker build -t my-awesome-app .
docker tag my-awesome-app:latest 123456789.dkr.ecr.us-east-1.amazonaws.com/my-awesome-app:latest
docker push 123456789.dkr.ecr.us-east-1.amazonaws.com/my-awesome-app:latest

# SSH into the server and run it
ssh -i your-key.pem ec2-user@your-server-ip
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 123456789.dkr.ecr.us-east-1.amazonaws.com
docker run -d -p 80:3000 123456789.dkr.ecr.us-east-1.amazonaws.com/my-awesome-app:latest
```

Replace `123456789` with your own AWS account ID.

Now your app is running in a Docker container on AWS!

## Real-World Scenario: Multi-Environment Setup

I organize my Terraform files like this to keep things clean and easy to manage:

```text
terraform/
├── main.tf              # Basic setup
├── variables.tf         # Things you can change
├── outputs.tf           # Things to remember after creation
├── networking.tf        # Networks and firewalls
├── servers.tf           # EC2 instances
└── environments/
    ├── dev.tfvars       # Settings for development
    ├── staging.tfvars   # Settings for testing
    └── prod.tfvars      # Settings for production
```

**Why organize this way?**
- Keep code organized and easy to find
- Separate settings for each environment
- Easy to scale and maintain

**Deploy to different environments:**
```bash
# Test it first (development)
terraform apply -var-file="environments/dev.tfvars"

# Later, deploy to production
terraform apply -var-file="environments/prod.tfvars"
```

The same Terraform code works everywhere, just with different settings!

## Getting Important Information Back

After Terraform creates resources, you might want to remember important details (like server IP addresses or database names). Use **outputs** for this:

```hcl
output "server_ip" {
  description = "The IP address of the web server"
  value       = aws_instance.web_server.public_ip
}

output "database_endpoint" {
  description = "Where to connect to your database"
  value       = aws_db_instance.main.endpoint
}
```

The second output only works if you also define an `aws_db_instance` named `main`. Remove it if you don't have a database.

After you run `terraform apply`, Terraform will show you these values automatically. You can also see them later with `terraform output`.

## Tips from Experience

1. **Always preview before doing**: Run `terraform plan` and read the output carefully
2. **Use the same setup everywhere**: One set of files for dev, staging, and production
3. **Keep sensitive data private**: Never put passwords or API keys in your code
4. **Organize your files**: Group related resources (all network stuff together, all servers together)
5. **Name things clearly**: Use descriptive names so you remember what each resource does
6. **Save state files safely**: Keep them backed up, don't share them by accident

## Common Mistakes I've Made

- **Didn't keep my state file safe**: Couldn't remember what I created, had to rebuild
- **Ran `terraform apply` in the wrong directory**: Accidentally deleted some servers
- **Made changes in AWS console instead of Terraform**: Terraform got confused and tried to undo my changes
- **Hardcoded server IPs**: Had to change every file when I moved servers
- **Didn't test on development first**: Broke production because I didn't test the changes

**The lesson:** Always test on dev first, keep everything in code, never manually change things in AWS console.

## Getting Started (Super Simple)

**Requirement:** You need an AWS account (free tier is fine) and an access key for an IAM user.

**Step 1: Install Terraform**

**Ubuntu / Debian:**

```bash
sudo apt update && sudo apt install -y gnupg wget lsb-release
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform
```

**Arch Linux:**

```bash
sudo pacman -S terraform
```

Check it works:

```bash
terraform -version
```

**Step 2: Install the AWS CLI and add your credentials**

Terraform uses the same credentials as the AWS CLI.

```bash
# Arch Linux
sudo pacman -S aws-cli-v2

# Ubuntu
sudo snap install aws-cli --classic
```

Then set your access key, secret key, and default region (`us-east-1`):

```bash
aws configure
aws sts get-caller-identity   # Should print your account ID
```

Never put your access keys inside `.tf` files.

**Step 3: Create a simple file called `main.tf`** in a new, empty folder
```hcl
provider "aws" {
  region = "us-east-1"
}

# Find the latest Amazon Linux 2023 image in this region
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023*-x86_64"]
  }
}

resource "aws_instance" "first_server" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"

  tags = {
    Name = "MyFirstServer"
  }
}
```

**Step 4: Run these commands**
```bash
terraform init    # Downloads AWS tools
terraform plan    # Shows what will happen
terraform apply   # Creates your server! Type "yes" to confirm
```

That's it! You now have a server running on AWS. You can see it in the EC2 console, or run `terraform show`.

**Step 5: Clean up when you're done**
```bash
terraform destroy  # Delete everything and stop paying for it
```

> [!WARNING]
> Running servers cost money once you are past the free tier. Always run `terraform destroy` when you finish testing.

Also add a `.gitignore` so state and provider files never end up in Git:

```text
.terraform/
*.tfstate
*.tfstate.*
```

## Conclusion

Terraform changed how I manage cloud resources. I still make mistakes — wrong directory, forgot to run `plan` — but having everything in code beats rebuilding from memory every time.
