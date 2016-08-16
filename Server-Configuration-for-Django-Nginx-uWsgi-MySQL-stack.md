In this tutorial, we will install all of the needed requirements for our "standard" Django-Nginx-uWsgi-Omeka stack.  This will all take place on a virtual machine created for us by IITS.  They can be contacted at [Prodesk](mailto:prodesk@haverford.edu). In this tutorial we will: 
<br>
1) Install Nginx<br>
2) Install Django<br>
3) Install uWsgi<br>
4) Install mySQL<br>
4) Install virtualenv<br>
5) Create an virtual environment for the project<br>
6) Install requirements in the virtualenv<br>

Connect to the virtual machine:
`$ ssh yourusername@virtualmachinename`
If you do not have a username on the server, one can be created by the DS librarians using `$ adduser <username>`
And `$ sudo usermod -a -G sudo <username>` Use control + D to disconnect SSH. 

Common command line commands: 
> ls = list<br> 
> pwd = show current location<br>
> cd = change directory <br>
> mv = move a file<br>
> adduser = add a new user, adduser newname<br>
> passwd = change password<br>
> vi = open and view a file (within vi use i to change text, esc, then :w to save changes.  Use :q to quit)<br>
 

Step 1: 

`$ Hi there, this is some code():`