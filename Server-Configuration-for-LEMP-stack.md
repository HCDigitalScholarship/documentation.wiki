In this tutorial, we will install all of the needed requirements for a LEMP stack (Linux, Nginx, MySQL, and PHP).  This will all take place on a virtual machine created for us by IITS.  They can be contacted at [Prodesk](mailto:prodesk@haverford.edu). In this tutorial we will: 
<br>
PART I:<br>
1) Install Nginx<br>
2) Install mySQL<br>
3) Install PHP <br>
4) Install and configure uWsgi<br>
6) Install PHP <br>
PART II:<br>
7) Install virtualenv<br>
8) Create an virtual environment for the project<br>
9) Install requirements in the virtualenv<br>
10) Step X: Install Git and Clone Your Project<br>

Connect to the virtual machine:
`$ ssh yourusername@virtualmachinename`
If you do not have a username on the server, one can be created by the DS librarians using `$ adduser <username>`
And `$ sudo usermod -a -G sudo <username>` Use `control + D` to disconnect from SSH and return to your local machine. 

Common commands: 
- `ls` list files in current directory
- `pwd` print the name of the current directory (stands for "print working directory")
- `locate` show the location of a file or directory
- `cd <directory-name>` change directory (you can supply a relative or absolute path)
- `mv <file-path> <destination>` move a file
- `vi <file-path>` open a file in the vi text editor (within vi press the `i` key to edit text, and `esc` then `:w` to save changes.  Use `:q` to quit)
- `scp` copy from one machine/server to another (ex. `$ scp /source/path/image.jpg user@server:/destination/path)` Note: when moving files onto a server, you'll typically need to copy to /tmp/ first then to the desired destination. 
- `sudo` run a command that requires security privileges.

**Step 1: Install Virtualenv**<br>
Since this is our first interaction with the apt packaging system in this session, we should update our local package index before we begin so that we are using the most up-to-date information:

`$ sudo apt-get update`<br>

Enter the following commands:<br> 
`$ sudo apt-get install python-virtualenv`<br>
`$ cd`<br>
`$ sudo mkdir /usr/local/lib/python-virtualenv`<br>
`$ cd /usr/local/lib/python-virtualenv`<br>

If you are using Python 3, make sure to specify the `--python=python3.X` flag (where X is the proper version number) in the following command. Otherwise, the virtual environment will be created with the default version of Python, which is typically Python 2.

`$ sudo virtualenv <project name>`<br>
`$ cd <project name>`<br>
Now you can activate your virtual environment.
`$ source bin/activate`<br>
Note how the command line has changed to show that you are running in a virtual environment.<br>
`(bridge) ajanco@bridge:/usr/local/lib/python-virtualenv/bridge$`

**Step 2: Install Git and Clone Your Project**<br>

`$ sudo apt-get install git`<br>

All of our projects live on [Github](https://github.com/HCDigitalScholarship).<br>
Find the project that you're working on and click on the title.  This will open the repository ("repo"). <br> Check the name of the branch and be sure that you're in the branch that you need.  Next, click on the "Clone or download" button.  A URL will appear.  Select and copy that address.
Back on the server:
`$ cd`  go to the root directory
`$ cd /srv/`this is the folder for data served by the server (/srv/www/, /srv/html, /var/www/ are also options).  
Whatever you choose, git is going to create a folder here with the name of the repo and its project files.
`$ sudo git clone https://github.com/HCDigitalScholarship/project_name.git`<br> The URL comes from the "Clone or download" button on Github. <br>
Enter your username and password from git. 

Common git commands:
> `$ git checkout <branch>` changes between branches
> `$ git freeze`
>`$ git stash`
[add init, push, pull and other stuff]

**Step X: Install Project Requirements**<br>
`$ sudo pip install -r requirements.txt`<br>

**Step x:Install Nginx**([source ](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-14-04-lts)) 

Begin by typing:
`$ sudo apt-get install nginx`<br>

You will probably be prompted for your user's password. Enter it to confirm that you wish to complete the installation. The appropriate software will be downloaded to your server and then automatically installed.

At this point, try visiting the IP or domain of your project.  You should see the Nginx welcome screen.  Congratulations!
To start nginx, you can also enter `$ sudo /etc/init.d/nginx start`

_**Configure nginx**_
Open up the default virtual host file.

`$ sudo vi /etc/nginx/sites-available/default`<br>

Select all and delete (actually move to buffer)
`:%d`<br>

Copy this [file ](https://github.com/HCDigitalScholarship/Documentation/blob/master/QI).  Then press `i` and paste (command-v).  

      server {
    listen 80;
    server_name pennstreaty.haverford.edu;
    root /usr/share/nginx/html;

    location /static/admin {
        alias /usr/local/lib/python-virtualenv/QI/lib/python2.7/site-packages/django/contrib/admin/static/admin;
    }

    location /static/ {
        alias /srv/QI/static_media/;
    }


    location /transcriber {
        try_files $uri /transcriber/index.php?$args;
        }

    location /qi/admin {
        try_files $uri /qi/admin/index.php?$args;
        }

    location /qi {
        try_files $uri /qi/index.php?$args;
        }

    location /themes {
        alias /usr/share/nginx/html/qi/themes;
        }

    location / {
        include /srv/QI/uwsgi_params;
        uwsgi_pass unix:/run/uwsgi/app/QI/QI.socket;
    }

    location ~ \.php$ {
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        include /etc/nginx/fastcgi_params;
        fastcgi_pass unix:/var/run/php5-fpm.sock;
        fastcgi_intercept_errors on;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }

}


This is the configuration file for a project called QI.  You'll need to go through the file and change QI to your project name throughout the file. 

Now restart Nginx with the new settings:
`$ sudo service nginx restart`

Here's something very cool.  From the commandline you can run `nginx -c /etc/nginx/nginx.conf -t` to have nginx check your configuration for errors.

Pay attention to the status message on the right [Ok] is great, [fail] means that the settings are yet correct.  You can check the error logs by typing: 
`$ tail 



**Step 4: Install MySQL ([source](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu))**<br>

MySQL is a powerful database management system used for organizing and retrieving data

To install MySQL, open terminal and type in these commands:

`sudo apt-get install mysql-server php5-mysql`<br>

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
PHP is an open source web scripting language that is widely use to build dynamic webpages.  You only need to install PHP if you're using Omeka, Drupal or another PHP-bases content management system. Otherwise, there's no need and you can skip to the next step. 

To install PHP, open terminal and type in this command.

`$ sudo apt-get install php5-fpm`<br>

Next, we need to make one small change in the php configuration. Open up php.ini:

`$ sudo nano /etc/php5/fpm/php.ini`<br>

Find the line, cgi.fix_pathinfo=1, and change the 1 to 0.  
 
`cgi.fix_pathinfo=0`<br>

Now press ctrl-O to save the change and ctrl-X to exit the viewer.

If this number is kept as 1, the php interpreter will do its best to process the file that is as near to the requested file as possible. This is a possible security risk. If this number is set to 0, conversely, the interpreter will only process the exact file path—a much safer alternative. 

[This next step may be optional, it was already set when I tried it]
We need to make another small change in the php5-fpm configuration. Open up www.conf:
`$ sudo nano /etc/php5/fpm/pool.d/www.conf`<br>

Find the line, listen = 127.0.0.1:9000, and change the 127.0.0.1:9000 to /var/run/php5-fpm.sock.
`listen = /var/run/php5-fpm.sock`
Save and Exit.

Restart php-fpm:

`sudo service php5-fpm restart`


**Step X: Set STATIC_ROOT and collectstatic**<br>

**Step X: Install uWsgi**<br>
`$ pip install uwsgi`<br>