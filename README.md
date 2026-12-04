# Amazon EKS (Elastic Kubernetes Service) — Cornell Notes

> **Run, Scale and Manage Kubernetes on AWS**

![AWS](https://img.shields.io/badge/AWS-EKS-FF9900?logo=amazonaws&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Managed-326CE5?logo=kubernetes&logoColor=white)
![DevOps](https://img.shields.io/badge/DevOps-Notes-2496ED)

**Subject:** AWS EKS
**Prepared by:** Rehmat Ullah
**Topics:** Cloud Computing · DevOps · AWS

![AWS EKS Cornell Notes Infographic](./AWS_EKS_Cornell_Notes_Infographic.png)

> 💡 **Remember:** *EKS = Managed Kubernetes on AWS*

---

## 📑 Table of Contents

1. [What is AWS EKS?](#1-what-is-aws-eks)
2. [Why Use EKS?](#2-why-use-eks)
3. [Key Features](#3-key-features)
4. [EKS Architecture](#4-eks-architecture)
5. [How EKS Works](#5-how-eks-works)
6. [Create an EKS Cluster (Step-by-Step)](#6-create-an-eks-cluster-step-by-step)
7. [Deploy an Application](#7-deploy-an-application)
8. [Node Groups & Scaling](#8-node-groups--scaling)
9. [Security & IAM](#9-security--iam)
10. [Pricing](#10-pricing)
11. [Best Practices](#11-best-practices)
12. [Summary / Key Takeaways](#-summary--key-takeaways)

---

## ❓ Cue Questions

| # | Question |
|---|----------|
| 1 | What is AWS EKS? |
| 2 | Why use EKS instead of managing Kubernetes manually? |
| 3 | What are the key features of EKS? |
| 4 | How does EKS work? |
| 5 | Steps to create an EKS cluster? |
| 6 | How to deploy an application? |
| 7 | How to manage nodes and scaling? |
| 8 | What are IAM roles and permissions? |
| 9 | What are the costs? |
| 10 | Best practices for EKS? |

---

## 1. What is AWS EKS?

**AWS EKS (Elastic Kubernetes Service)** is a **fully managed** Kubernetes service by AWS that makes it easy to run, scale and manage Kubernetes clusters in the cloud.

## 2. Why Use EKS?

- ✅ No need to manage the control plane
- ✅ Automatic updates & patching
- ✅ High availability & scalability
- ✅ Deep integration with AWS services
- ✅ Pay only for what you use

## 3. Key Features

- ✅ Managed Kubernetes control plane
- ✅ Auto scaling (node groups)
- ✅ Multiple compute options (EC2, Fargate)
- ✅ Integrated with IAM, VPC, CloudWatch
- ✅ Security & compliance

## 4. EKS Architecture

```
                 ┌──────────────────────────────┐
                 │   AWS Cloud                  │
                 │   Amazon EKS (Control Plane) │
                 └───────────────┬──────────────┘
                                 │
          ┌──────────────────────┼──────────────────────┐
          ▼                      ▼                      ▼
   ┌─────────────┐        ┌─────────────┐        ┌─────────────┐
   │ Worker Nodes│        │ Worker Nodes│        │ Worker Nodes│
   │    (EC2)    │        │    (EC2)    │        │    (EC2)    │
   └──────┬──────┘        └──────┬──────┘        └──────┬──────┘
          └──────────────────────┼──────────────────────┘
                                 ▼
                    ┌─────────────────────────┐
                    │ Your Applications (Pods)│
                    └─────────────────────────┘
```

## 5. How EKS Works

1. You create an EKS cluster.
2. AWS provides a managed control plane (API server, etc.).
3. You add worker nodes (EC2 or Fargate).
4. Deploy and run your applications using Kubernetes.

## 6. Create an EKS Cluster (Step-by-Step)

**1. Create cluster using AWS CLI**

```bash
aws eks create-cluster --name my-cluster --region us-east-1
```

**2. Or using `eksctl`**

```bash
eksctl create cluster --name my-cluster --region us-east-1
```

**3. Check cluster**

```bash
aws eks describe-cluster --name my-cluster
```

> **Note:** The raw `aws eks create-cluster` command also requires additional parameters in practice (e.g. `--role-arn` and `--resources-vpc-config`). `eksctl` is the easiest way to get started since it handles these for you.

## 7. Deploy an Application

**1. Update kubeconfig**

```bash
aws eks update-kubeconfig --name my-cluster
```

**2. Deploy a sample app**

```bash
kubectl apply -f deployment.yaml
```

**3. Check pods**

```bash
kubectl get pods
```

## 8. Node Groups & Scaling

- ✅ **Add a node group:**
  ```bash
  aws eks create-nodegroup ...
  ```
- ✅ **Auto Scaling:** AWS handles it automatically.
- ✅ Use EC2 or Fargate profiles.

## 9. Security & IAM

- ✅ Use **IAM Roles for Service Accounts (IRSA)**.
- ✅ Limit permissions with **least privilege**.
- ✅ Enable encryption (at rest and in transit).

## 10. Pricing

**Pay for:**

- Control Plane (metered)
- Worker Nodes (EC2 / Fargate)
- Data Transfer

✅ Use **Fargate** to reduce management overhead.

## 11. Best Practices

- ✅ Use Managed Node Groups
- ✅ Enable logging & monitoring
- ✅ Use least-privilege IAM
- ✅ Keep Kubernetes updated
- ✅ Use VPC & Security Groups

---

## 📝 Summary / Key Takeaways

- ✅ AWS EKS is a managed Kubernetes service.
- ✅ It helps you run containerized applications at scale with high availability.
- ✅ Just focus on your workloads — AWS handles the complexity.

---

## 🔗 Useful Links

- [Amazon EKS Documentation](https://docs.aws.amazon.com/eks/)
- [eksctl](https://eksctl.io/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)

---

<p align="center">
  Prepared by <b>Rehmat Ullah</b> · <i>Build · Deploy · Scale</i>
</p>
