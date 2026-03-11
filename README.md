# AWS Home Lab – IaC with Terraform and Tailscale

## What I Built

This is an infrastructure as code project I put together to deepen my understanding of cloud networking and showcase what I can do with real tools. I used Terraform to build out an AWS environment without touching the AWS console, and connected it back to my home lab using Tailscale.

My home lab runs on a repurposed laptop running Proxmox, which hosts the Ubuntu VM I used as my development machine throughout this project.

## Architecture
```
Home Lab (Proxmox)
      |
  Tailscale VPN
      |
  AWS VPC (us-east-1)
  ├── Public Subnet
  │     └── EC2 (Ubuntu, nginx web server)
  └── Private Subnet
        └── RDS (PostgreSQL database)
```

## Technologies Used

- **Terraform** – provisioned all AWS infrastructure as code
- **AWS VPC** – custom network with public and private subnets
- **AWS EC2** – Ubuntu web server running nginx
- **AWS RDS** – managed PostgreSQL database (private subnet only)
- **Tailscale** – VPN mesh network connecting my home lab to the AWS VPC
- **Proxmox** – bare metal hypervisor running on my home lab
- **Git/GitHub** – version control

## What Terraform Builds

- VPC with a /16 CIDR block
- Public subnet with internet gateway and route table
- Two private subnets across separate availability zones
- Security groups with least privilege rules (RDS only accepts connections from EC2)
- EC2 instance with nginx installed automatically on boot via user data
- RDS PostgreSQL instance in the private subnet
- SSH key pair for secure EC2 access

## Networking

The trickiest part of this project was getting the networking right. Setting up Tailscale as a subnet router so my Proxmox machine could reach private AWS IPs took some troubleshooting, but once it clicked it was worth it. My home lab can now ping the EC2's private IP directly as if it were on my local network.

## Security Decisions

- RDS is not publicly accessible — only reachable from within the VPC
- `terraform.tfvars` is excluded from version control via `.gitignore` to keep credentials off GitHub
- Security groups follow least privilege — the database only accepts traffic from the EC2 security group, nothing else

## How to Deploy

1. Clone the repo
2. Install Terraform and AWS CLI
3. Run `aws configure` with your credentials
4. Create a `terraform.tfvars` file with your values (see `variables.tf` for reference)
5. Run `terraform init`
6. Run `terraform plan` to preview
7. Run `terraform apply` to build

## Tear Down
```bash
terraform destroy
```

This will remove all AWS resources. RDS takes around 10 minutes to fully delete.
