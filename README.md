# Basic Employee Onboarding (AD)(RBAC)
## Problem Statement
Northstar Medical Group is a fictional healthcare company with 200+ employees, used for this lab scenario. Its previous managed service provider (MSP) left identity management disorganized and lacking a clear structure. Manual processes made user setup inconsistent and access difficult to track.This created HIPAA compliance risk, because the company could not easily show who had access to what.

## Solution Overview
I created a new Active Directory domain, NMG.com on Windows Server 2019 Virtual Machine. I designed four Organizational Units (OUs) for Finance, HR, IT and Operations, with a matching security group for each department. Every new hire is assigned a role and gets exactly the access that role is defined to have. I created 15 users into their departments to make access consistent and easier to audit. I also resolved an access incident (NMG-0047) caused by a user being in the wrong OU. I moved the user into the correct OU and also change their security group. 

## Video Walkthrough
[Add your video walkthrough link placeholder here. You will record this tomorrow and update this link so visitors can see a live demonstration of your lab environment.]

## Tools Used
* Windows Server
* Active Directory Domain Services
* VirtualBox
* UTM
* RBAC
* GitHub
* 
## Project Timeline
* Day 1: Domain creation and domain controller promotion
* Day 2: Organizational unit and security group design
* Day 3: User provisioning and RBAC implementation
* Day 4: Incident response and resolution (NMG-0047)
* Day 5: Documentation and case study packaging
  
## Key Accomplishments
* Built the NMG.com domain from scratch on Windows Server 2019
* Configured a static IP address (192.168.1.10) for the domain controller
* Designed four department OUs: Finance, HR, IT and Operations
* Created 15 user accounts across the four departments
* Organized 15 users into four department OUs with role-based security groups
* Implemented role-based access control using department security groups
* Diagnosed the root cause of incident NMG-0047: a wrong OU and security group
* Restored the corrrect placement and group membership for the affected user
* Resolved incident NMG-0047 by correcting a user's OU and group membership
* Documented the build and the incident resolution in GitHub
  
