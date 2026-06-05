
 EC2 Overview – Week 2 Compute Lab

## ◆ What EC2 is
Amazon Elastic Compute Cloud (EC2) is a web service provided by AWS that allows users to run virtual servers (instances) in the cloud. These instances provide scalable computing capacity, enabling users to deploy applications without investing in physical hardware.

EC2 instances can be configured with different CPU, memory, storage, and networking capabilities based on workload requirements.

---

## ◆ Why Organizations Use EC2
Organizations use EC2 for several reasons:

- **Scalability** – Easily scale up or down depending on demand.
- **Cost Efficiency** – Pay only for what you use.
- **Flexibility** – Supports multiple operating systems and configurations.
- **Reliability** – High availability through AWS global infrastructure.
- **Speed of Deployment** – Instances can be launched within minutes.

---

## ◆ Instance Type Selected
- **Instance Type:** t2.micro (Free Tier Eligible)
- **vCPU:** 1
- **Memory:** 1 GiB
- **Use Case:** Suitable for small applications, testing, and learning environments.

---

## ◆ Security Group Configuration
The following inbound rules were configured:

| Type        | Protocol | Port Range | Source      | Description           |
|-------------|----------|------------|-------------|-----------------------|
| SSH         | TCP      | 22         | My IP       | Secure remote access  |
| HTTP        | TCP      | 80         | 0.0.0.0/0   | Web traffic access    |

Outbound rules:
- Allowed all traffic (default setting)

---

## ◆ Screenshots Captured
The following screenshots were taken during the lab:

1. EC2 Instance creation page
2. Instance running status
3. Security Group configuration
4. Successful SSH connection (terminal)
5. Output of executed commands
6. CloudWatch metrics dashboard

*(Attach screenshots in this folder if required)*

---

## ◆ Lessons Learned
- Learned how to launch and configure an EC2 instance.
- Understood the importance of security groups for controlling access.
- Gained experience connecting to an instance via SSH.
- Explored basic Linux terminal commands.
- Reviewed monitoring using AWS CloudWatch.
- Understood cost considerations when running cloud resources.

---

# ◉ LAB COMPLETION CHECKLIST

- [x] EC2 Instance Created  
- [x] Security Group Configured  
- [x] Connected Successfully  
- [x] Terminal Commands Executed  
- [x] CloudWatch Reviewed  
- [x] Screenshots Captured  
- [x] GitHub Documentation Completed  
