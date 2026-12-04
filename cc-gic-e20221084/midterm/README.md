# Midterm Practical Exam — Variant 12 (Allow-List Network ACLs and an Incident IP Block)

- **Student name:** MAI Hongleng
- **Student ID:** e20221084
- **Learner Lab user name:** MAI_HONGLENG
- **Blocked public IP:** 203.144.81.104/32
- **Date completed:** 2026-12-04

## 1. Custom VPC

![VPC, subnets, and route table](images/01-fw-vpc-subnets.png)

## 2. Allow-List NACLs

![Web NACL rules](images/02-fw-web-nacl-rules.png)

![App NACL rules](images/03-fw-app-nacl-rules.png)

## 3. Acceptance Tests

![Internet access to app port 8080 is blocked](images/04-app-8080-blocked.png)

![Web to app traffic and software updates](images/05-web-to-app-and-updates.png)

![Web tier in the browser](images/06-browser-web-tier.png)

## 4. Incident Block

![DENY rule for my /32](images/07-block-my-ip-rule.png)

![Browser blocked, CloudShell allowed](images/08-blocked-vs-cloudshell.png)

## 5. README Question

**Why no Security Group could do it (1–3 sentences):**

Security Groups are stateful and support allow rules only; they do not support explicit deny rules. Network ACLs are stateless and support both allow and deny rules, so I used a higher-priority DENY rule to block my specific public IP address while allowing other sources, such as AWS CloudShell.

## Clean-Up Confirmation

- [x] `fw-web`, `fw-app`, `fw-web-sg`, `fw-app-sg`, `fw-igw`, and `fw-vpc` (with both NACLs) deleted.
