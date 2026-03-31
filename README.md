# AWS Auto Scaling Web Application

## Project Overview
This project demonstrates how to deploy a scalable web application on AWS using **EC2, Auto Scaling Group (ASG), and Application Load Balancer (ALB)**.

The system automatically scales EC2 instances based on CPU utilization, ensuring:
- High Availability  
- Load Distribution  
- Cost Optimization  

---

## Step-by-Step Implementation

### Step 1: Launch and Configure EC2
- Created an EC2 instance with:
  - Instance type  
  - Key pair  
  - Security group  

- Connected to EC2:
```bash
ssh -i your-key.pem ubuntu@<EC2-Public-IP>
```

- Installed required packages:
```bash
sudo apt update
sudo apt install nginx git -y
```

- Deployed website:
```bash
sudo cp -r AWS_Auto-Scaling/* /var/www/html/
```

---

### Step 2: Create Custom AMI
- Created an **AMI (Amazon Machine Image)** from the configured EC2 instance  
- Used this AMI to launch identical instances automatically  

---

### Step 3: Create Launch Template
Configured a Launch Template with:
- Custom AMI  
- Instance type  
- Security group  
- Key pair  

Used by Auto Scaling Group to create new EC2 instances  

---

### Step 4: Configure Load Balancer
- Created a **Target Group**  
- Created an **Application Load Balancer (ALB)**  
- Attached Target Group to ALB  
- Registered EC2 instances  

---

### Step 5: Create Auto Scaling Group
- Selected the Launch Template  
- Attached the Load Balancer  
- Configured:
  - Minimum instances  
  - Maximum instances  
  - Desired capacity  

---

### Step 6: Configure Scaling Policy
- Go to **Automatic Scaling**
- Click **Create Dynamic Scaling Policy**
- Choose:
  - Target Tracking Scaling Policy  
  - Metric: **Average CPU Utilization**  
- Set target value = **50%**

### Scaling Behavior
- CPU > 50% → Add EC2 instance  
- CPU < 50% → Remove EC2 instance  

---
## Architecture Workflow

1. EC2 instance hosts the application  
2. AMI is created from EC2  
3. Launch Template uses AMI  
4. Target Group connects instances  
5. Load Balancer distributes traffic  
6. Auto Scaling Group manages scaling  

---

---

## Screenshots

### EC2 Instances

<img width="1906" height="763" alt="Auto scaling EC2" src="https://github.com/user-attachments/assets/66d058e7-f51b-4883-a61e-f92ffb3eaf2e" />

### Target Groups

<img width="1882" height="772" alt="Auto Scaling Target Groups" src="https://github.com/user-attachments/assets/f3797b24-2b9b-4768-ac56-72b553f63020" />

### Launh Templets
<img width="1898" height="762" alt="Auto Scaling Launch Templete" src="https://github.com/user-attachments/assets/67798b6c-62e9-4ba9-9c2f-82510dfd69cb" />

### Load Balancing
<img width="1868" height="802" alt="Auto Scaling Load Balancer" src="https://github.com/user-attachments/assets/5be1b5cb-0589-41c5-b300-23070ea1020e" />

### Auto Scaling Groups
<img width="1915" height="732" alt="Auto scaling " src="https://github.com/user-attachments/assets/ff75e74d-0832-4c9b-a87f-2d7d74f0092d" />

### Final Output
<img width="1907" height="990" alt="auto scalling 1" src="https://github.com/user-attachments/assets/7700e424-96c0-48fd-b639-4e3c2cff92aa" />









---
