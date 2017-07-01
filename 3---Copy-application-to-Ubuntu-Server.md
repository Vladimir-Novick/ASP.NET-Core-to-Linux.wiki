* Create application folder

         sudo mkdir /var/www/beprotb
		 
* Upload Files using FTP Client application ( Like FileZilla )

		from:   bin/Release/netcoreapp1.1/ubuntu.16.04-x64/publish	
		to:	  /var/www/beprotb	 


* Using chmod +x filename make the application executable.

			sudo chmod +x BeproTB


* Launching Your App on Linux . Performance test your app before launch as service.

			sudo ./BeproTB
			
* Show  running processes and kill then

Sample : 

		sudo ps aux | grep beprotb
		
			xxxx 18215 11.5 5.2 277244 108540 ? Sl 03:20 2:38 /var/www/beprotb/beprotb

		sudo kill 18215

Now that the ASP.NET Core service is started, we can test to make sure the default page is available.

Before we do that, we need to adjust the firewall to allow our requests to get to the service. If you followed the prerequisites, you will have a ufw firewall enabled currently.

 Allow traffic to that port by typing:

			sudo ufw allow 5001


With the firewall modified, you can access the default splash page by going to your domain or IP address followed by :5001 in a web browser:

			http://server_domain_or_IP:5001