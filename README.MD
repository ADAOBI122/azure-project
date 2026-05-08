Secure LAMP Stack Deployment on Azure
Author: UDOYE ADAOBI
Role: Junior Cloud Engineer
Project: Startup Web Application Deployment

### Project Overview:
This project involves deploying a scalable, secure, and automated LAMP stack (Linux, Apache, MySQL, PHP) 
on Microsoft Azure. The architecture separates the web logic from the data layer to ensure security and performance🏗

###Architecture Design
Web Server (VM1): Ubuntu 22.04 LTS running Apache and PHP.
Database Server: Ubuntu 22.04 LTS running MySQL 8.0.
Automation: Ansible (Control Node) used for idempotent configuration.

Security:
Network Security Groups (NSG) and VNet Peering for isolated private communication.

##Implementation 

StepsTask 1: Infrastructure Setup (Azure Portal)
Virtual Machines: Launched two Azure VMs (vm1 and db-server).
Networking:Web Server (10.0.0.4): Allowed Port 80 (HTTP) from Any and Port 22 (SSH) from My any.
Database Server (10.1.0.4): Restricted Port 3306 (MySQL) to the Web Server Private IP only and Port 22 (SSH) from My any .
VNet Peering: Since the VMs were on different VNets (10.0.x.x and 10.1.x.x), a VNet Peering bridge was established to allow 
private communication.

Task 2: LAMP Stack Setup(a) Web Server (Ansible Automation)I created an Ansible inventory and playbook to automate the 
web server configuration.
Inventory (inventory.yml): Defined the host IP, azureuser, and the .pem private key path.
Playbook (playbook.yml):Updated apt cache.Installed apache2, php, and php-mysql.
Enabled Apache to start on boot.
Execution: ansible-playbook -i inventory.yml playbook.yml --limit web_servers


(b) Database Server (Manual Setup)Installed MySQL: sudo apt install mysql-server.
Security Hardening: Ran mysql_secure_installation to remove anonymous users and disallow remote root login.
Configuration: Updated /etc/mysql/mysql.conf.d/mysqld.cnf to set bind-address = 0.0.0.0.

Database Creation:sqlCREATE DATABASE studentdb;
CREATE TABLE students (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(100));
INSERT INTO students (name) VALUES ('UDOYE ADAOBI');
CREATE USER 'webuser'@'10.0.0.4' IDENTIFIED BY 'password123';
GRANT ALL PRIVILEGES ON studentdb.* TO 'webuser'@'10.0.0.4';

##Web Application Logic
Created /var/www/html/index.php on the web server to:Display the hostname and my name.
Connect to the database via its Private IP (10.1.0.4).
Fetch and display the record from the students table.🛠️ 

##Challenges & SolutionsChallenge: 

HTTP Error 500 / Connection Timeout.
Cause: The Web and DB servers were in different Virtual Networks (10.0 and 10.1).
Solution: Established VNet Peering in the Azure portal and updated the MySQL bind-address to 0.0.0.0.
Challenge: Permission Denied (SSH).Cause: Default Azure username is azureuser, not ubuntu.
Solution: Updated the Ansible inventory file with the correct ansible_user.🔒

 Security SummaryNo Public DB Access: The MySQL port is completely blocked from the internet.
Whitelisting: Only the Web Server's internal IP can talk to the Database.

##Least Privilege: 
The web application uses a restricted webuser account instead of the root account.

 Deliverables Included in SubmissionScreenshots of the running web application showing data from the DB.

Azure Console screenshots showing both VMs.
Architecture Diagram showing current traffic flow and future scaling (Load Balancer).

