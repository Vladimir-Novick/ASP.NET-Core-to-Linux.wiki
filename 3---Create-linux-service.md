* Create service definition file:
	  
	       /lib/systemd/system/beprotb.service
		   
 			sudo nano /lib/systemd/system/beprotb.service
			
*  file context:
			
				[Unit]
					Description= BeproTB
					
				[Service]
					ExecStart=/var/www/beprotb/BeproTB
					Restart=always
					RestartSec=60
					SyslogIdentifier=beprotb
					Environment=ASPNETCORE_ENVIRONMENT=Production

				[Install]
					WantedBy=bepro.target
	  
* Make folder 

       /etc/systemd/system/bepro.target.wants

* Make service as enabled :

		sudo  systemctl enable /lib/systemd/system/beprotb.service

* Remove ( disable ) service:

		sudo  systemctl disable beprotb.service
			
* Start service :
				
		sudo service beprotb start

* Check service status:

			sudo service beprotb status	

* You can use next command: 

			sudo service beprotb stop
			sudo service beprotb start
			sudo service beprotb restart
			sudo service beprotb status
*    check if service enable :
			systemctl is-enabled beprotb.service

            