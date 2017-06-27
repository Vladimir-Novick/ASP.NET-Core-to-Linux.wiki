1 Create new folder 

    example : /var/www/beprotb3

2 Copy all files to new directory
3 Set file as executable

   example:

		sudo chmod a+x /var/www/beprotb3/BeproTB

3 Modify service definition file like here :

    example:
		[Unit]
		   Description= UpStart Net Core App - BeproTB
		   After=network.target network-online.target
		   Wants=network-online.target

		[Service]
		   ExecStart=/var/www/beprotb3/BeproTB
		   WorkingDirectory=/var/www/beprotb3
		   StandardOutput=null
		   Restart=always
		   RestartSec= 120
		   SystemlogIdentifier=beprotb
		   KillMode=control-group
		   Environment=ASPNETCORE_ENVIRONMENT=Production

		[Install]
		   WantedBy=multi-user.target
		   Alias=beprotb.service

4  Reload systemd 

		sudo systemctl daemon-reload

5 Stop and start your service

		sudo service beprotb stop
		sudo service beprotb start

6 Check your service is started:
 

		xxxx:~$ service beprotb status
		● beprotb.service - UpStart Net Core - BeproTB
		   Loaded: loaded (/lib/systemd/system/beprotb.service; enabled; vendor preset:
		   Active: active (running) since Sun 2017-06-18 10:47:07 UTC; 1h 32min ago
		 Main PID: 3876 (BeproTB)
			Tasks: 29
		   Memory: 9.9G
			  CPU: 1min 28.081s
		   CGroup: /system.slice/beprotb.service
				   └─3876 /var/www/beprotb3/BeproTB
		   