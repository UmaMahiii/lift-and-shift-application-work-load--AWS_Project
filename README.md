# VProfile Project on AWS

This project demonstrates a **multi-tier application deployment** on **Amazon Web Services (AWS)**.  
It uses EC2 instances for different services (Database, Cache, Messaging, and Application), Route53 for DNS, S3 for artifacts storage, and Auto Scaling for high availability.

---

## 🏗️ Architecture Overview

The VProfile application consists of:
- **db01** → MariaDB (database)
- **mc01** → Memcached (caching)
- **rmq01** → RabbitMQ (messaging queue)
- **app01** → Ubuntu with Tomcat (application server)
- **S3 bucket** → Stores deployment artifacts (`vprofile-v2.war`)
- **Route53** → Configured for internal DNS resolution
- **AMI & Auto Scaling Group** → Provides scalability and resilience

---

## ⚙️ Setup Instructions

### 1. Security Group Update
Every day (or when IP changes), update your **Security Group inbound rule** with your current IP:
```bash
aws ec2 authorize-security-group-ingress --group-id <sg-id> --protocol tcp --port 22 --cidr <your-ip>/32
```

---

### 2. Connect to Instances
Example (DB server):
```bash
ssh -i vprofile-prod-key.pem ec2-user@<db01-public-ip>
```

---

### 3. Verify Services
- **MariaDB**  
  ```bash
  systemctl status mariadb
  mysql -u admin -padmin123 accounts
  ```
- **Memcached**  
  ```bash
  systemctl status memcached
  ```
- **RabbitMQ**  
  ```bash
  systemctl status rabbitmq-server
  ```

---

### 4. Configure Route53
Add private IPs of all instances to your hosted zone (`db01.vprofile.in`, `mc01.vprofile.in`, `rmq01.vprofile.in`, etc.) for internal resolution.

Test:
```bash
ping db01.vprofile.in
```

---

### 5. Deploy Application Artifact
1. Build the WAR file:
   ```bash
   mvn install
   ```
2. Upload to S3:
   ```bash
   aws s3 cp target/vprofile-v2.war s3://vprofile-las-artifactsunique/
   ```
3. Download to app01:
   ```bash
   aws s3 cp s3://vprofile-las-artifactsunique/vprofile-v2.war /tmp/
   ```
4. Deploy to Tomcat:
   ```bash
   systemctl stop tomcat10
   rm -rf /var/lib/tomcat10/webapps/ROOT*
   cp /tmp/vprofile-v2.war /var/lib/tomcat10/webapps/ROOT.war
   systemctl start tomcat10
   ```

---

### 6. Scaling & AMIs
- AMI created for app server  
- Auto Scaling Group configured for elasticity  

---

## 📂 Project Structure
```bash
.
├── src/                 # Source code
├── docs/                # Documentation
├── scripts/             # Deployment/automation scripts
├── pom.xml              # Maven build file
├── README.md            # Documentation
```

---

## 🔒 Notes
- Always ensure correct naming (`ROOT.war`) when deploying WAR files.  
- Use `systemctl daemon-reload` if unit files change.  

---

## 📜 License
This project is for **educational & demo purposes**.  
