# WordPress Website Deployment on AWS EC2 (AmazonLinux with LAMP Stack)
## 📖 Introduction :
This project demonstrates the deployment of a dynamic WordPress website on an AWS EC2 instance usingAmazon Linux OS. The setup uses the LAMP stack (Linux, Apache, MySQL, PHP) to host and run the WordPress application. The goal of this project is to understand real-world cloud deployment, server configuration, and database integration.

---

##  🏗 Architecture Diagram:
![](/img/arc%20diagram.png)



## 🚀Step-by-Step Deployment Guide:
    1️⃣ Launch EC2 Instance:
        1.Go to AWS Management Console
        2.Launch a new EC2 instance
        3.Choose Amazon Linux AMI
        4.Select instance type (t2.micro - free tier)
        5.Configure security group:
        6.Allow HTTP (Port 80)
        7.Allow SSH (Port 22)
        8.Launch instance and download key pair
![](/img/Screenshot%202026-04-29%20182048.png)


    2️⃣ Connect to EC2:
```bash
ssh -i your-key.pem ec2-user@your-public-ip
```
![](/img/Screenshot%202026-04-29%20182539.png)

    3️⃣ Installation of LAMP:
``` bash
sudo yum update
sudo yum install httpd mariadb105-server php -y
sudo systemctl start httpd mariadb php-fpm
sudo systemctl enable httpd mariadb php-fpm

```
![](/img/Screenshot%202026-04-29%20182716.png)
![](/img/Screenshot%202026-04-29%20183001.png)

    4️⃣ Taking url from GIT:
![](/img/Screenshot%202026-04-29%20183228.png)

    5️⃣ Decompress the file from git:
``` bash
sudo tar -xvzf latest.tar.gz
```
![](/img/Screenshot%202026-04-29%20183354.png)

    6️⃣ Installation of connector:
```bash
sudo yum install php8.5-mysqlnd.x86_64 -y
```
![](/img/Screenshot%202026-04-29%20183453.png)

    7️⃣ Configure Web Files:

```bash
sudo mysql -u root -p
create database wordpressdb;
use wordpressdb;
show tables;
```
![](/img/Screenshot%202026-04-29%20183752.png)


    8️⃣ Hit the public ip:
![](/img/output.png)

After clicking on let's go

![](/img/lets%20go.png)

    9️⃣ Giving permission to apache user as owner:
![](/img/Screenshot%202026-04-29%20215019.png)

now apache can create a file and it will submit and show the success!

![](/img/succes.png)

    🔟 Login to wordpress:
    username : root
    password : root
![](/img/login.png)

After login you will access the wordpress!!

    1️⃣1️⃣Access the WORDRESS!!
![](/img/interface.png)

    1️⃣2️⃣Data is stored in database:
![](/img/database%20entery.png)

Data of users that i have fill in website

![](/img/show%20entry.png)


## 📋 Summary:
This project successfully demonstrates deploying a WordPress website on AWS EC2 using Amazon Linux andLAMP stack. It covers all essential steps from launching an instance to configuring a database and connectingit with WordPress. This hands-on project helps in understanding real-time cloud deployment and servermanagement



