# E7-lab-Static-Website-Hosting-on-EC2-using-NGINX
objective :   Launching an Amazon EC2 instance, installing a web server like NGINX, placing website files in the server’s web root, and serving the site through the instance’s public IP.

# step 1Launch the EC2 instance

Create an EC2 instance with:

Amazon Linux / Ubuntu

Allow HTTP (80) and SSH (22) in the Security Group.


# step2 Connect to the server

From your terminal:

ssh -i key.pem ec2-user@PUBLIC-IP


#step 3 Install NGINX

For Amazon Linux:


sudo yum install nginx -y


#step 4 Start the web server


sudo systemctl start nginx


sudo systemctl enable nginx


Check status:

systemctl status nginx

#step 5 Go to the web root directory

NGINX serves websites from:

/usr/share/nginx/html

Move into the folder:

cd /usr/share/nginx/html

Check files:

ls

#step 6 Remove default files (optional)

sudo rm -rf ./*


#step 7 Upload your website

Copy your website zip from your local system:

scp -i key.pem website.zip ec2-user@PUBLIC-IP:/home/ec2-user


#step 8. Unzip the website


unzip website.zip

Usually this creates a folder like:

neogym-html


#step 9. Move website files to the web root

Copy all files from the folder:

sudo cp -r neogym-html/* /usr/share/nginx/html/


Now confirm:

ls /usr/share/nginx/html

You should see:

index.html
css
js
images


#step 10 Restart NGINX


sudo systemctl restart nginx


 #step11 Open the website

In the browser enter:

http://PUBLIC-IP

Your website should load.







   

