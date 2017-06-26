The goal of this article is to get your services up and running again, even after a crash or reboot.

Those need an [Install] section with a WantedBy= that specifies the unit which that new service wants to become a dependency . Very commonly this is multi-user.target, which is roughly equivalent to start on runlevel in upstart; 

* You must modify service definition:

 
		[Unit]
		   Description= UpStart Net Core App - BeproTB
		   After=network.target network-online.target
		   Wants=network-online.target

		[Service]
		   ExecStart=/var/www/beprotb2/BeproTB
		   WorkingDirectory=/var/www/beprotb2
		   StandardOutput=null
		   Restart=always
		   RestartSec= 120
		   SystemlogIdentifier=beprotb
		   KillMode=control-group
		   Environment=ASPNETCORE_ENVIRONMENT=Production

		[Install]
		   WantedBy=multi-user.target
		   Alias=beprotb.service
		   
		   
* After modify serice description you must reload systemd manager configuration

		sudo systemctl daemon-reload
		
* Stop and start service:

			sudo service beprotb stop
			
* Start the service and enable at start up.			
			
 			sudo systemctl enable /lib/systemd/system/beprotb.service

This will create a symbolic link from the system's copy of the service file  :/etc/systemd/system/some_target.target.wants/beprotb.service

To disable the service from starting automatically, you can type:

 			sudo systemctl disable beprotb.service


Ubuntu 16.04 uses systemd instead of init, so most services are done via systemctl, rather than service and /etc/init.d scripts

[For more details please look Ubuntu documentation ](http://manpages.ubuntu.com/manpages/xenial/man8/update-rc.d.8.html)
			
* Check if it's running::
		
   
		xxxx:~$ service beprotb status
		● beprotb.service - UpStart Net Core - BeproTB
		   Loaded: loaded (/lib/systemd/system/beprotb.service; enabled; vendor preset:
		   Active: active (running) since Sun 2017-06-18 10:47:07 UTC; 1h 32min ago
		 Main PID: 3876 (BeproTB)
			Tasks: 29
		   Memory: 9.9G
			  CPU: 15min 28.081s
		   CGroup: /system.slice/beprotb.service
				   └─3876 /var/www/beprotb2/BeproTB
### Test

* To test that these are working, you can:

1. Reboot the server, then verify that the service is up
		
		sudo reboot
		

2. Search for the process number:
		
		sudo ps -ef | grep beprotb
		
3. Kill the process:
		
		sudo kill -9 process_number
		
4. Wait 2 minutes, then verify that the service is back up
