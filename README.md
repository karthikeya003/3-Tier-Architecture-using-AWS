**Overview**
This project demonstrates the design and implementation of a secure, scalable, and highly available 3-tier architecture on Amazon Web Services (AWS).
The architecture separates the application into three logical layers:
-Web Layer,
-Application Layer,
-Database Layer.
This separation improves security, scalability, and performance.

**Architecture Diagram**
User → Internet Gateway → Web Tier (EC2)
       ↓
   Application Tier (EC2)
       ↓
   Database Tier (RDS)

**AWS Services Used**
Amazon VPC (VPC) – Isolated network environment.
Amazon EC2 (EC2) – Virtual servers for web & app layers.
Internet Gateway – Enables internet access for public subnets.  
NAT Gateway – Secure outbound internet access for private subnets.
Amazon RDS (RDS) – Managed database service.

**Architecture Breakdown**
1️ Web Tier (Public Subnet)
   Hosted on EC2 instances.
   Accessible via the Internet Gateway.
   Handles HTTP/HTTPS requests.
2️ Application Tier (Private Subnet)
   Hosted on EC2 instances.
   Processes business logic.
   Not directly accessible from the internet.
3️ Database Tier (Private Subnet)
   Hosted on RDS.
   Stores application data securely.
   Only accessible from the application tier.

**Scalability & High Availability **
Multi-AZ deployment for RDS.
Stateless application design.
Easy horizontal scaling of EC2 instances.
Load balancing (can be extended with ALB).

   
   
