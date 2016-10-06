## Step 1 - Install Omeka

Log in to the ds-omeka server:<br>
`$ ssh user@ds-omeka`<br>
Change to the directory for projects:<br>
`$ cd /var/www/html`<br>
Make a new directory for the project:<br>
`$ mkdir project_name`<br>

~Get the file~
Start by visiting the [Omeka download page](https://omeka.org/download/). 
Copy the address of the newest version by right clicking on the Download Omeka button and "Copy Link Address."
Back in the terminal, type `$ wget http://omeka.org/files/omeka-2.4.1.zip` (where http://omeka.org... is the link address).
`sudo unzip omeka.zip` (where omeka.zip is the name of the file that you've downloaded). 

~Change ownership to www-data~
`sudo chown -R www-data:www-data omeka_project_name/`
To check that the change has been made `ls -al`

create database
in phpMyAdmin create database
give omeka permissions on new database

edit db.ini
 you'll get apache mod_rewrite error
 just add install.php to url
 