## Step 1 - Install Omeka

~Log in to the ds-omeka server~<br>
`$ ssh user@ds-omeka`<br>
Change to the directory for projects:<br>
`$ cd /var/www/html`<br>
Make a new directory for the project:<br>
`$ sudo mkdir project_name`<br>

~Get the file~<br>
Start by visiting the [Omeka download page](https://omeka.org/download/). <br>
Copy the address of the newest version by right clicking on the Download Omeka button and "Copy Link Address."<br>
Back in the terminal:<br> `$ sudo wget http://omeka.org/files/omeka-2.4.1.zip` (where http://omeka.org... is the link address).<br>
`$ sudo unzip omeka-2.4.1.zip`<br>
A little house cleaning, delete the zip:<br>
`$ sudo rm omeka-2.4.1.zip`<br>

~Change ownership to www-data~
If you enter `ls -al` you'll see that the Omeka directory permissions<br>
`sudo chown -R www-data:www-data omeka_project_name/`
To check that the change has been made `ls -al`

create database
in phpMyAdmin create database
give omeka permissions on new database

edit db.ini
 you'll get apache mod_rewrite error
 just add install.php to url
 