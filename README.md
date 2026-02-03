VPC & Networking:
A custom VPC was created with a /16 CIDR block and three subnets—one public and two private—to ensure secure network segregation.

EC2 & IIS Setup:
A Windows EC2 instance was launched in the public subnet, and IIS was installed to host a website successfully.

AMI & Launch Template:
An AMI was created from the configured instance and used to design a launch template for consistent deployments.

Auto Scaling & Load Balancer:
An Auto Scaling Group with an Application Load Balancer was configured to ensure high availability, scalability, and efficient traffic distribution.
