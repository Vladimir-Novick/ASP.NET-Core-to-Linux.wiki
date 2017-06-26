If you want copy you files by network your must  install the Samba Server and its dependencies with apt.

Samba is available in the Ubuntu repositories. 
       
       sudo apt-get install -y samba samba-common python-glade2 system-config-samba
       
It will install the Samba version 4.3.9-Ubuntu.
To configure samba, edit the file /etc/samba/smb.conf

       sudo nano /etc/samba/smb.conf
       

