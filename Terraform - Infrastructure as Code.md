# Terraform — Infrastructure as Code

> Dokumentasi lengkap tentang Terraform: konsep, komponen, workflow, dan best practices untuk provisioning infrastructure.

## Daftar Isi

- [Apa itu Terraform?](#apa-itu-terraform)
- [Kenapa Pakai Terraform?](#kenapa-pakai-terraform)
- [Arsitektur & Cara Kerja](#arsitektur--cara-kerja)
- [Konsep Inti](#konsep-inti)
  - [Providers](#providers)
  - [Resources](#resources)
  - [Data Sources](#data-sources)
  - [Variables](#variables)
  - [Outputs](#outputs)
  - [State](#state)
  - [Modules](#modules)
  - [Workspaces](#workspaces)
  - [Provisioners](#provisioners)
  - [Functions & Expressions](#functions--expressions)
- [Instalasi](#instalasi)
- [Struktur Project](#struktur-project)
- [Terraform CLI Cheat Sheet](#terraform-cli-cheat-sheet)
- [Contoh Penggunaan](#contoh-penggunaan)
  - [Setup AWS EC2](#setup-aws-ec2)
  - [Multi-environment dengan Modules](#multi-environment-dengan-modules)
- [State Management](#state-management)
  - [Remote State dengan S3](#remote-state-dengan-s3)
  - [State Locking](#state-locking)
- [Terraform Cloud](#terraform-cloud)
- [Best Practices](#best-practices)
- [Perbandingan dengan Tool Lain](#perbandingan-dengan-tool-lain)
- [Referensi](#referensi)

---

## Apa itu Terraform?

Terraform adalah **Infrastructure as Code (IaC) tool** yang dikembangkan oleh **HashiCorp**. Terraform dipakai untuk **provision dan manage infrastructure** di cloud, on-premises, dan layanan lainnya melalui API.

### Karakteristik Utama

| Aspek | Keterangan |
|---|---|
| **Declarative** | Lu definisin **state akhir** yang diinginkan, Terraform yang figuring out caranya |
| **Multi-cloud** | Support 1000+ providers (AWS, GCP, Azure, dll) |
| **State-aware** | Tahu perbedaan antara config saat ini dan config yang diinginkan |
| **Plan & Preview** | Lihat perubahan SEBELUM apply — safety net |
| **Version-controlled** | Config disimpan di file `.tf` (HCL), siap di-track di Git |
| **Agentless** | Komunikasi via API provider — gak perlu install agent |

### HCL — HashiCorp Configuration Language

Terraform pakai **HCL**, yang mirip JSON tapi lebih readable:

```hcl
# Ini lebih enak dibaca daripada JSON
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
}
```

---

## Kenapa Pakai Terraform?

### vs Manual (Click di Console)
```
Manual:   Login AWS Console → klik EC2 → pilih AMI → pilih type → configure → NEXT → NEXT → Launch
          Lalu lagi untuk yang kedua...
          Lalu lagi untuk yang ketiga...

Terraform: terraform apply
           → Semua ke-provision otomatis, konsisten, repeatable
```

### Keuntungan

1. **Speed** — Provision ratusan resource dalam menit
2. **Consistency** — Gak ada config drift
3. **Versioning** — Semua config di Git
4. **Collaboration** — Tim bisa review infra changes via PR
5. **Safety** → `plan` dulu sebelum `apply`
6. **Multi-cloud** — Satu tool untuk semua cloud
7. **Documentation** → Config file ADALAH dokumentasi infrastructure

---

## Arsitektur & Cara Kerja

```
┌──────────────────────────────────────────────────────┐
│                    WORKSTATION                         │
│                                                       │
│   ┌─────────┐   ┌──────────┐   ┌──────────────────┐  │
│   │ main.tf │   │ vars.tf  │   │ terraform.tfvars │  │
│   └────┬────┘   └────┬─────┘   └────────┬─────────┘  │
│        │              │                  │             │
│        └──────────────┼──────────────────┘             │
│                       │                                │
│              ┌────────▼────────┐                       │
│              │   Terraform     │                       │
│              │   Engine        │                       │
│              └────────┬────────┘                       │
│                       │                                │
│              ┌────────▼────────┐                       │
│              │  terraform.tfstate│                      │
│              └────────┬────────┘                       │
└───────────────────────┼──────────────────────────────┘
                        │ API calls (HTTPS)
       ┌────────────────┼────────────────┐
       │                │                │
  ┌────▼────┐     ┌─────▼─────┐   ┌─────▼─────┐
  │   AWS   │     │   GCP     │   │   Azure   │
  │ Provider│     │ Provider  │   │ Provider  │
  └─────────┘     └───────────┘   └───────────┘
```

### Terraform Workflow

```
┌──────────┐     ┌──────────┐     ┌──────────┐
│  WRITE   │────▶│  PLAN    │────▶│  APPLY   │
│  (.tf)   │     │ (preview)│     │ (execute)│
└──────────┘     └──────────┘     └──────────┘
                                       │
                                       ▼
                                 ┌──────────┐
                                 │  STATE   │
                                 │(.tfstate)│
                                 └──────────┘
```

1. **Write** — Tulis config di file `.tf`
2. **Init** — `terraform init` — download providers dan setup
3. **Plan** — `terraform plan` — lihat perubahan yang akan dilakukan
4. **Apply** — `terraform apply` — execute changes
5. **Destroy** — `terraform destroy` — hapus semua resource

---

## Konsep Inti

### Plugins yang connect Terraform ke cloud providers, SaaS, dan API lainnya.

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region  = "ap-southeast-1"
  profile = "default"
}
```

### Resources

**Resource** adalah unit infrastructure — instance, database, VPC, DNS record, dll.

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t2.micro"

  tags = {
    Name        = "web-server"
    Environment = var.environment
  }
}
```

> Format: `resource "<TYPE>" "<NAME>" { ... }`

### Data Sources

**Data source** buat baca existing data (yang bukan dibuat oleh Terraform):

```hcl
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-*"]
  }
}

# Pakai di resource lain
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id  # Merujuk ke data source
  instance_type = "t2.micro"
}
```

### Variables

Input untuk membuat config lebih flexible:

```hcl
# variables.tf
variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t2.micro"
}

variable "environment" {
  description = "Environment name"
  type        = string
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}

variable "allowed_ports" {
  description = "List of allowed ports"
  type        = list(number)
  default     = [22, 80, 443]
}
```

Cara pass variables:

```bash
# Via CLI
terraform apply -var="instance_type=t2.large"

# Via file
terraform apply -var-file="production.tfvars"

# Via environment variable
TF_VAR_instance_type=t2.large terraform apply
```

### Outputs

Output dari Terraform yang bisa dipakai atau di-share:

```hcl
output "instance_public_ip" {
  description = "Public IP of the web server"
  value       = aws_instance.web.public_ip
}

output "instance_id" {
  value = aws_instance.web.id
}
```

```bash
# Lihat outputs
terraform output
terraform output instance_public_ip
```

### State

**State** (`terraform.tfstate`) adalah mapping antara config lu dan real-world resources.

```json
{
  "version": 4,
  "terraform_version": "1.7.0",
  "resources": [
    {
      "type": "aws_instance",
      "name": "web",
      "instances": [{
        "attributes": {
          "id": "i-0abcdef1234567890",
          "public_ip": "54.1.2.3"
        }
      }]
    }
  ]
}
```

> **State PENTING.** Tanpa state, Terraform gak tau apa yang udah dibuat.

### Modules

**Module** adalah container untuk multiple resources yang dipakai bersama. Mirip roles di Ansible.

```hcl
# modules/ec2/main.tf
variable "instance_type" {}
variable "environment" {}

resource "aws_instance" "this" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = var.instance_type

  tags = {
    Environment = var.environment
  }
}

output "instance_id" {
  value = aws_instance.this.id
}

# modules/ec2/versions.tf
terraform {
  required_version = ">= 1.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

Pakai module:

```hcl
module "web_server" {
  source        = "./modules/ec2"
  instance_type = "t2.micro"
  environment   = "production"
}

output "web_server_id" {
  value = module.web_server.instance_id
}
```

### Workspaces

Workspaces buat manage **multiple environments** dengan config yang sama:

```bash
# Buat workspace baru
terraform workspace new staging
terraform workspace new production

# Lihat workspace aktif
terraform workspace show

# List semua workspace
terraform workspace list

# Switch workspace
terraform workspace select staging
```

```hcl
# Pakai workspace name di config
resource "aws_instance" "web" {
  instance_type = terraform.workspace == "production" ? "t2.large" : "t2.micro"

  tags = {
    Environment = terraform.workspace
  }
}
```

### Provisioners

**Provisioners** buat jalanin script di local atau remote setelah resource dibuat. **Last resort** — pakai provisioner kalau gak ada opsi lain.

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t2.micro"

  # Remote provisioner
  provisioner "remote-exec" {
    inline = [
      "sudo apt update",
      "sudo apt install -y nginx",
      "sudo systemctl start nginx",
    ]

    connection {
      type        = "ssh"
      user        = "ubuntu"
      private_key = file("~/.ssh/id_rsa")
      host        = self.public_ip
    }
  }

  # Local provisioner
  provisioner "local-exec" {
    command = "echo ${self.public_ip} >> ips.txt"
  }
}
```

> **Best practice:** Pakai provisioner kalau gak bisa pakai cloud-init, user_data, atau Ansible.

### Functions & Expressions

```hcl
# String interpolation
name = "${var.project}-${var.environment}"

# Conditional
instance_type = var.environment == "prod" ? "t2.large" : "t2.micro"

# For loop (di output)
output "all_ips" {
  value = { for k, v in aws_instance.web : k => v.public_ip }
}

# Splat
output "all_ips_splat" {
  value = aws_instance.web[*].public_ip
}

# Coalescing
name = coalesce(var.custom_name, "default-name")

# Lookup
region_config = lookup(var.region_defaults, var.region, var.region_defaults["default"])

# Merge
all_tags = merge(var.default_tags, var.extra_tags)
```

---

## Instalasi

### Linux

```bash
# Via package manager
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform

# Via snap
sudo snap install terraform --classic
```

### macOS

```bash
brew tap hashicorp/tap
brew install hashicorp/tap/terraform
```

### Windows (via Chocolatey)

```powershell
choco install terraform
```

### Verify

```bash
terraform --version
```

---

## Struktur Project

### Simple Project
```
project/
├── main.tf          # Main config
├── variables.tf     # Variable declarations
├── outputs.tf       # Output definitions
├── terraform.tfvars # Variable values (jangan commit kalau ada secret)
└── versions.tf      # Provider & Terraform version constraints
```

### Production-Grade Project
```
project/
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── terraform.tfvars
│   │   └── backend.tf
│   ├── staging/
│   │   ├── main.tf
│   │   └── terraform.tfvars
│   └── production/
│       ├── main.tf
│       └── terraform.tfvars
├── modules/
│   ├── networking/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── compute/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── database/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
├── scripts/
│   └── bootstrap.sh
├── .gitignore
├── Makefile
└── README.md
```

### .gitignore

```gitignore
# Terraform files
*.tfstate
*.tfstate.backup
.terraform/
.terraform.lock.hcl
*.tfvars
*.tfvars.json
_override.tf
_override.tf.json
```

---

## Terraform CLI Cheat Sheet

```bash
# Init — download providers & setup
terraform init
terraform init -upgrade          # upgrade providers

# Validate — check syntax
terraform validate

# Format — auto-format .tf files
terraform fmt
terraform fmt -recursive

# Plan — preview changes
terraform plan
terraform plan -out=tfplan       # save plan ke file
terraform plan -var-file=prod.tfvars
terraform plan -destroy          # plan untuk destroy

# Apply — execute changes
terraform apply
terraform apply tfplan           # apply dari saved plan
terraform apply -auto-approve    # skip confirmation
terraform apply -target=resource.target  # apply specific resource only

# Destroy — hapus semua resource
terraform destroy
terraform destroy -target=resource.target

# State management
terraform state list
terraform state show resource.name
terraform state mv old_name new_name
terraform state rm resource.name
terraform import resource.name id

# Output
terraform output
terraform output -json

# Workspace
terraform workspace list
terraform workspace new staging
terraform workspace select staging

# Graph — generate dependency graph
terraform graph | dot -Tsvg > graph.svg
```

---

## Contoh Penggunaan

### Setup AWS EC2

```
project/
├── main.tf
├── variables.tf
├── outputs.tf
├── versions.tf
└── terraform.tfvars
```

**versions.tf**
```hcl
terraform {
  required_version = ">= 1.7.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

**variables.tf**
```hcl
variable "aws_region" {
  type    = string
  default = "ap-southeast-1"
}

variable "instance_type" {
  type    = string
  default = "t2.micro"
}

variable "environment" {
  type    = string
  default = "dev"
}

variable "allowed_ssh_cidr" {
  type    = string
  default = "0.0.0.0/0"  # Di production, ganti IP lu
}
```

**main.tf**
```hcl
provider "aws" {
  region = var.aws_region
}

# Data source — cari AMI Ubuntu terbaru
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-*"]
  }
}

# Security Group
resource "aws_security_group" "web" {
  name_prefix = "${var.environment}-web-"
  description = "Security group for web server"

  ingress {
    description = "SSH"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [var.allowed_ssh_cidr]
  }

  ingress {
    description = "HTTP"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "HTTPS"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name        = "${var.environment}-web-sg"
    Environment = var.environment
  }

  lifecycle {
    create_before_destroy = true
  }
}

# EC2 Instance
resource "aws_instance" "web" {
  ami                    = data.aws_ami.ubuntu.id
  instance_type          = var.instance_type
  vpc_security_group_ids = [aws_security_group.web.id]
  key_name               = aws_key_pair.deployer.key_name

  # Install nginx via user_data
  user_data = <<-EOF
    #!/bin/bash
    apt update
    apt install -y nginx
    systemctl start nginx
    systemctl enable nginx
  EOF

  tags = {
    Name        = "${var.environment}-web-server"
    Environment = var.environment
  }
}

# SSH Key
resource "aws_key_pair" "deployer" {
  key_name   = "${var.environment}-deployer-key"
  public_key = file("~/.ssh/id_rsa.pub")
}
```

**outputs.tf**
```hcl
output "instance_public_ip" {
  value = aws_instance.web.public_ip
}

output "instance_id" {
  value = aws_instance.web.id
}

output "security_group_id" {
  value = aws_security_group.web.id
}
```

**terraform.tfvars**
```hcl
environment   = "dev"
instance_type = "t2.micro"
aws_region    = "ap-southeast-1"
```

### Multi-environment dengan Modules

**modules/vpc/main.tf**
```hcl
variable "cidr_block" {}
variable "environment" {}

resource "aws_vpc" "this" {
  cidr_block = var.cidr_block

  tags = {
    Name        = "${var.environment}-vpc"
    Environment = var.environment
  }
}

resource "aws_subnet" "public" {
  count             = 2
  vpc_id            = aws_vpc.this.id
  cidr_block        = cidrsubnet(var.cidr_block, 8, count.index)
  availability_zone = data.aws_availability_zones.available.names[count.index]

  tags = {
    Name = "${var.environment}-public-${count.index + 1}"
  }
}

resource "aws_internet_gateway" "this" {
  vpc_id = aws_vpc.this.id

  tags = {
    Name = "${var.environment}-igw"
  }
}

data "aws_availability_zones" "available" {
  state = "available"
}

output "vpc_id" {
  value = aws_vpc.this.id
}

output "public_subnet_ids" {
  value = aws_subnet.public[*].id
}
```

**environments/production/main.tf**
```hcl
module "vpc" {
  source      = "../../modules/vpc"
  cidr_block  = "10.0.0.0/16"
  environment = "production"
}

module "web" {
  source        = "../../modules/ec2"
  instance_type = "t2.large"
  environment   = "production"
  subnet_id     = module.vpc.public_subnet_ids[0]
}
```

---

## State Management

### Remote State dengan S3

**JANGAN simpan state di local untuk project yang di-collaborate.** Pakai remote backend:

```hcl
# backend.tf
terraform {
  backend "s3" {
    bucket         = "my-terraform-state-bucket"
    key            = "production/terraform.tfstate"
    region         = "ap-southeast-1"
    encrypt        = true
    dynamodb_table = "terraform-state-lock"
  }
}
```

Buat S3 bucket dan DynamoDB table untuk locking:

```hcl
# Ini harus dibuat dulu, satu kali saja (manual atau separate Terraform project)
resource "aws_s3_bucket" "terraform_state" {
  bucket = "my-terraform-state-bucket"
}

resource "aws_s3_bucket_versioning" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

resource "aws_dynamodb_table" "terraform_lock" {
  name         = "terraform-state-lock"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"

  attribute {
    name = "LockID"
    type = "S"
  }
}
```

### State Locking

**State locking** mencegah dua orang jalanin `terraform apply` bersamaan (yang bisa corrupt state):

```
Person A: terraform apply 🔒 Lock acquired
Person B: terraform apply ⏳ Waiting for lock...
Person A: terraform apply done 🔓 Lock released
Person B: terraform apply 🔒 Lock acquired
```

DynamoDB table di atas yang handle locking ini.

---

## Terraform Cloud

**Terraform Cloud** adalah managed service dari HashiCorp untuk:

- **Remote state storage** — gak perlu setup S3
- **Remote operations** — `plan` dan `apply` jalan di Terraform Cloud runner
- **Collaboration** — tim bisa review plan sebelum apply
- **Private module registry** — share modules antar team
- **Policy as Code** — enforce rules dengan Sentinel/OPA
- **Cost estimation** — lihat estimasi biaya sebelum apply

```hcl
terraform {
  cloud {
    organization = "my-org"

    workspaces {
      name = "production"
    }
  }
}
```

---

## Best Practices

### 1. Pakai Remote State
Jangan pernah simpan `terraform.tfstate` di local untuk project production.

### 2. Always Plan Before Apply
```bash
terraform plan -out=tfplan
terraform apply tfplan
```
Review plan output SEBELUM apply.

### 3. Constrain Versions
```hcl
terraform {
  required_version = ">= 1.7.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

### 4. Pakai `terraform fmt` di Pre-commit
```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/antonbabenko/pre-commit-terraform
    rev: v1.86.0
    hooks:
      - id: terraform_fmt
      - id: terraform_validate
      - id: terraform_tflint
```

### 5. Naming Convention
```hcl
# Gunakan consistent naming
tags = {
    Name        = "${var.project}-${var.environment}-web"
    Environment = var.environment
    Project     = var.project
    ManagedBy   = "terraform"
  }
```

### 6. Pakai Data Sources, Hardcode Jangan
```hcl
# Bad
ami = "ami-0c55b159cbfafe1f0"

# Good
data "aws_ami" "ubuntu" {
  most_recent = true
  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-*"]
  }
}
```

### 7. Small, Focused Modules
Jangan bikin satu module yang ngelakuin segalanya. Pisahin per concern.

### 8. Ignore State di Git
```gitignore
*.tfstate
*.tfstate.backup
.terraform/
```

### 9. Encrypt State
Selalu enable encryption untuk state storage (S3 SSE, GCS CMEK, dll).

### 10. Pakai `create_before_destroy`
```hcl
lifecycle {
  create_before_destroy = true
}
```
Prevent downtime saat resource di-replace.

---

## Perbandingan dengan Tool Lain

| Aspek | Terraform | Pulumi | AWS CDK | CloudFormation |
|---|---|---|---|---|
| **Language** | HCL | TypeScript, Python, Go, dll | TypeScript, Python, Go, dll | JSON/YAML |
| **State** | Manual/state file | Managed by Pulumi Service | Managed by AWS | Managed by AWS |
| **Multi-cloud** | Yes | Yes | AWS only | AWS only |
| **Learning Curve** | Low (HCL simple) | Medium (need to know programming) | Medium (need to know programming) | Medium-High (YAML/JSON verbose) |
| **Plan/Diff** | Yes | Yes | Yes (via CFN) | Yes (Change Sets) |
| **Provider Ecosystem** | 1000+ | Growing | AWS, growing | AWS only |

### Terraform vs Ansible?

| | Terraform | Ansible |
|---|---|---|
| **Fokus** | Provisioning infrastructure | Config management + deployment |
| **Approach** | Declarative (state-based) | Procedural + Declarative |
| **Lifecycle** | Create, read, update, destroy | Install, configure, deploy |
| **State** | Stateful (tfstate) | Stateless |
| **Best For** | Bikin server, database, network | Setup OS, install package, deploy app |

> **Best combo:** Terraform untuk bikin infrastructure → Ansible untuk konfigurasi setelah itu.

---

## Referensi

- **Official Docs:** https://developer.hashicorp.com/terraform/docs
- **Language Reference:** https://developer.hashicorp.com/terraform/language
- **Provider Registry:** https://registry.terraform.io
- **Best Practices:** https://developer.hashicorp.com/terraform/cloud-docs/recommended-practices
- **Style Guide:** https://developer.hashicorp.com/terraform/language/syntax/style
- **Terraform Cloud:** https://app.terraform.io

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*
