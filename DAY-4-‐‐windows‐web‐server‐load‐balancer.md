Setting Up a Windows Web Server on EC2 
1. Launch the EC2 Instance 
o Create and launch an EC2 instance with a Windows 
operating system. 
o Ensure that RDP and HTTP ports are open in the security 
group. 
2. Access the Instance 
o Connect to the instance using Remote Desktop Protocol 
(RDP). 
3. Install Web Server (IIS) Role 
o Open Server Manager from the Start menu. 
o Click on Add roles and features. 
o Select Role-based or feature-based installation and click 
Next. 
o Choose the target server and click Next. 
o Select Web Server (IIS) and click Add Features when 
prompted. 
o Click Next several times to proceed with the default settings. 
o Click Install to start the installation, then click Close when 
f
 inished. 
4. Prepare the Web Root Directory 
o Open File Explorer and navigate to C:\inetpub\wwwroot. 
o Delete any existing files in this directory. 
5. Create a Simple HTML File 
o Open Notepad and create a simple HTML file. 
o Add your desired content. 
o Save the file as index.html in the C:\inetpub\wwwroot 
directory. 
o When saving, select All Files as the file type to ensure it's 
saved as an HTML file, not a text file. 
o Delete the Notepad file after saving. 
Your Windows web server is now set up and ready to serve the 
index.html file. You can test it by accessing the public IP address of your 
EC2 instance in a web browser. 