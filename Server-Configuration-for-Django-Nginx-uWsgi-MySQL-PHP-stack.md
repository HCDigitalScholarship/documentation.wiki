In this tutorial, we will install all of the needed requirements for a Django-Nginx-uWsgi-MySQL-PHP stack.  This will all take place on a virtual machine created for us by IITS.  They can be contacted at [Prodesk](mailto:prodesk@haverford.edu). In this tutorial we will: 
<br>
1) Install Nginx<br>
2) Install mySQL<br>
3) Install PHP <br>
4) Install uWsgi<br>
5) Install Django<br>
6) Install PHP <br>
7) Install virtualenv<br>
8) Create an virtual environment for the project<br>
9) Install requirements in the virtualenv<br>

Connect to the virtual machine:
`$ ssh yourusername@virtualmachinename`
If you do not have a username on the server, one can be created by the DS librarians using `$ adduser <username>`
And `$ sudo usermod -a -G sudo <username>` Use control + D to disconnect from SSH and return to your local machine. 

Common command line commands: 
> ls = list<br> 
> pwd = show current location<br>
> locate = show the location of a file or directory<br>
> cd = change directory <br>
> mv = move a file<br>
> adduser = add a new user, adduser newname<br>
> passwd = change password<br>
> vi = open and view a file (within vi use i to change text, esc, then :w to save changes.  Use :q to quit)<br>
 

**Step 1:Install Nginx**([source ](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-14-04-lts)) 

Since this is our first interaction with the apt packaging system in this session, we should update our local package index before we begin so that we are using the most up-to-date information. Afterwards, we will install nginx:

`$ sudo apt-get update`<br>
`$ sudo apt-get install nginx`<br>

You will probably be prompted for your user's password. Enter it to confirm that you wish to complete the installation. The appropriate software will be downloaded to your server and then automatically installed.

At this point, try visiting the IP or domain of your project.  You should see the Nginx welcome screen.  Congratulations!


HERE is where I will discuss Nginx settings--
`$ sudo service nginx restart`<br>


**Step 4: Install MySQL ([source](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu))**<br>

MySQL is a powerful database management system used for organizing and retrieving data

To install MySQL, open terminal and type in these commands:

`sudo apt-get install mysql-server libapache2-mod-auth-mysql php5-mysql`<br>
During the installation, MySQL will ask you to set a root password. If you miss the chance to set the password while the program is installing, it is very easy to set the password later from within the MySQL shell.

Once you have installed MySQL, we should activate it with this command:

`sudo mysql_install_db`<br>
Finish up by running the MySQL set up script:

`sudo /usr/bin/mysql_secure_installation`<br>
The prompt will ask you for your current root password.

Type it in.

Enter current password for root (enter for none): 

OK, successfully used password, moving on...
Then the prompt will ask you if you want to change the root password. Go ahead and choose N and move on to the next steps.

It’s easiest just to say Yes to all the options. At the end, MySQL will reload and implement the new changes.

By default, a MySQL installation has an anonymous user, allowing anyone
to log into MySQL without having to have a user account created for
them.  This is intended only for testing, and to make the installation
go a bit smoother.  You should remove them before moving into a
production environment.

Remove anonymous users? [Y/n] y                                            
 ... Success!

Normally, root should only be allowed to connect from 'localhost'.  This
ensures that someone cannot guess at the root password from the network.

Disallow root login remotely? [Y/n] y
... Success!

By default, MySQL comes with a database named 'test' that anyone can
access.  This is also intended only for testing, and should be removed
before moving into a production environment.

Remove test database and access to it? [Y/n] y
 - Dropping test database...
 ... Success!
 - Removing privileges on test database...
 ... Success!

Reloading the privilege tables will ensure that all changes made so far
will take effect immediately.

Reload privilege tables now? [Y/n] y
 ... Success!

Cleaning up...
Once you're done with that you can finish up by installing PHP.

**Step 5: Install PHP**
PHP is an open source web scripting language that is widely use to build dynamic webpages.

To install PHP, open terminal and type in this command.

`sudo apt-get install php5 libapache2-mod-php5 php5-mcrypt`<br>

After you answer yes to the prompt twice, PHP will install itself.

It may also be useful to add php to the directory index, to serve the relevant php index files:

`sudo nano /etc/apache2/mods-enabled/dir.conf`<br>

Add index.php to the beginning of index files. The page should now look like this:

<IfModule mod_dir.c>

          DirectoryIndex index.php index.html index.cgi index.pl index.php index.xhtml index.htm

</IfModule>