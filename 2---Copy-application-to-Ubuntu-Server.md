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