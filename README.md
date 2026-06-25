# ☁️ AWS Infrastructure Labs

Laboratório prático de infraestrutura na AWS — EC2, VPC, S3, IAM e automação.

[![Status](https://img.shields.io/badge/Status-Em_Desenvolvimento-yellow?style=flat)]()
[![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)]()

---

## 🎯 Objetivo

Praticar e documentar a criação de infraestrutura na AWS seguindo boas práticas — VPCs seguras, instâncias EC2, gerenciamento de acesso com IAM, armazenamento com S3 e automação com scripts e AWS CLI.

---

## 🛠️ Tecnologias usadas

- AWS EC2 (instâncias virtuais)
- AWS VPC (redes privadas virtuais)
- AWS S3 (armazenamento de objetos)
- AWS IAM (controle de acesso)
- AWS Security Groups (firewall)
- AWS CLI
- Bash (scripts de automação)
- Linux (Ubuntu Server nas instâncias)

---

## 🧱 Arquitetura

```
[ VPC: 10.0.0.0/16 ]
   ├── Subnet Pública  (10.0.1.0/24)
   │     └── EC2: Web Server + Elastic IP
   └── Subnet Privada  (10.0.2.0/24)
         └── EC2: App Server (sem acesso direto)
                     |
               [ NAT Gateway ]
                     |
              [ Internet Gateway ]
```

> Diagrama detalhado: `/images/arquitetura-vpc.png`

---

## ⚙️ Passo a passo

### Lab 1 — Criação de VPC e subnets

```bash
# Criar VPC via AWS CLI
aws ec2 create-vpc --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=lab-vpc}]'

# Criar subnet pública
aws ec2 create-subnet \
  --vpc-id vpc-XXXXXXXX \
  --cidr-block 10.0.1.0/24 \
  --availability-zone us-east-1a
```

### Lab 2 — Subir instância EC2 com Linux

```bash
# Lançar instância EC2
aws ec2 run-instances \
  --image-id ami-0c02fb55956c7d316 \
  --instance-type t2.micro \
  --key-name minha-chave \
  --subnet-id subnet-XXXXXXXX \
  --security-group-ids sg-XXXXXXXX
```

### Lab 3 — Configurar IAM com mínimo privilégio

```bash
# Criar política customizada
aws iam create-policy \
  --policy-name S3ReadOnly \
  --policy-document file://policies/s3-readonly.json

# Criar usuário e associar política
aws iam create-user --user-name lab-user
aws iam attach-user-policy \
  --user-name lab-user \
  --policy-arn arn:aws:iam::ACCOUNT:policy/S3ReadOnly
```

> Scripts e policies completos em `/scripts/` e `/docs/`

---

## 🖼️ Prints

<!-- Adicionar capturas de tela do console AWS aqui -->
> Imagens disponíveis em `/images/`

---

## 📚 O que aprendi

- Criação e configuração de VPCs com subnets públicas e privadas
- Lançamento e gerenciamento de instâncias EC2
- Controle de acesso com IAM (usuários, grupos, políticas)
- Configuração de Security Groups como firewall
- Armazenamento e permissões no S3
- Automação de infraestrutura via AWS CLI e Bash
- Conceito de mínimo privilégio em ambientes cloud
