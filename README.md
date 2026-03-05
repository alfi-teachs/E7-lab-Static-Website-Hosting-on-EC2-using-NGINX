# E7-lab-Static-Website-Hosting-on-EC2-using-NGINX
objective :   Launching an Amazon EC2 instance, installing a web server like NGINX, placing website files in the server’s web root, and serving the site through the instance’s public IP.


1. Launch the EC2 instance

Create an EC2 instance with:

Amazon Linux / Ubuntu

Allow HTTP (80) and SSH (22) in the Security Group.


2. Connect to the server

From your terminal:

ssh -i key.pem ec2-user@PUBLIC-IP


3. Install NGINX

For Amazon Linux:


sudo yum install nginx -y


4. Start the web server


sudo systemctl start nginx
sudo systemctl enable nginx


Check status:

systemctl status nginx
