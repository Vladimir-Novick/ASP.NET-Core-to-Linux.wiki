* Start by copying the file for the first domain:


		sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/beprotb.conf



* Edit site definition on the folder  /etc/apache2/sites-available
			
		cd /etc/apache2/sites-available

		sudo nano beprotb.conf
					
file context:

		<VirtualHost *:80>
			ProxyPreserveHost On
			ProxyPass / http://http://127.0.0.1:5001/
			ProxyPassReverse / http://127.0.0.1:5001/
			ServerName beprotb.sgcombo.com
		</VirtualHost>

* After you create virtual host file, you must enable them.

		sudo a2ensite beprotb.conf
					
* Restart Apache service

		sudo service apache2 restart

* You can use command:

		sudo service apache2 stop

		sudo service apache2 start

		sudo service apache2 restart

		sudo service apache2 status