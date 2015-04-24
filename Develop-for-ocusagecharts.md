## Starting with development.
**Step 1**:
Fork the ocusagecharts repository, and clone it on your machine. In this example I am using my repository

```git clone https://github.com/arnovr/ocusagecharts.git```

**Step 2**:
To start developing you need a local working owncloud box. 
By using vagrant this will be setup for you, the command:

```vagrant up```

This command will take a while, it will provision the machine with ocusagecharts. Once it is finished, you could point your browser to:

```http://ocusagecharts.box``` and you should have a working owncloud instance with ocusagecharts installed.
Username and password for owncloud are vagrant


Requirements:
- Linux machine ( mac should work but is untested )
- vagrant ( http://www.vagrantup.com )
- ansible http://docs.ansible.com