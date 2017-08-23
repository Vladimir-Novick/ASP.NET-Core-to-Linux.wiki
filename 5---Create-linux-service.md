We want to be able to run ASP.NET Core application as a service, so we will set up systemd service file.

* Create service definition file:
	  
	       /lib/systemd/system/beprotb.service
		   
 			sudo nano /lib/systemd/system/beprotb.service
			
Paste the following contents into your service file. Modify the value of **ExecStart** and **WorkingDirectory** if necessary to match the value you found on your system. 
			
				[Unit]
					Description= BeproTB
					
				[Service]
					ExecStart=/var/www/beprotb/BeproTB
  					WorkingDirectory=/var/www/beprotb
					Restart=on-failure
					RestartSec=60
					SyslogIdentifier=beprotb
					Environment=ASPNETCORE_ENVIRONMENT=Production
					Environment='LOG_DIR=/var/www/beprotb/log'

				[Install]
					WantedBy=bepro.target
	  
* Make folder 

       /etc/systemd/system/bepro.target.wants

* Make service as enabled :

		sudo  systemctl enable /lib/systemd/system/beprotb.service

* Remove ( disable ) service:

		sudo  systemctl disable beprotb.service
			
* Start your service by typing: :
				
		sudo service beprotb start

or 

		sudo systemctl start beprotb

* Check service status:

			sudo service beprotb status	

* You can use next command: 

			sudo service beprotb stop
			sudo service beprotb start
			sudo service beprotb restart
			sudo service beprotb status

*    check if service enable :

		
			systemctl is-enabled beprotb.service
		
**You can check your service configuration as**
			
			systemd-analyze verify beprotb.service

**check the name of the service:**

			service --status-all

