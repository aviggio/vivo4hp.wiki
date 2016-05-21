Per instructions at https://github.com/lawlesst/vivo-vagrant

1. Download and install Virtualbox
2. Download and install Vagrant
3. Clone git@github.com:lawlesst/vivo-vagrant.git -- I use GitHub Desktop client for Mac
4. Bring up command line app


     $ cd ~\GitHub\lawlesst\vivo-vagrant

     $ vagrant up

5. This process will take several minutes depending on the speed of our computer and Internet connection -- when it is complete you should see a "VIVO Installed" message.
6. To install Karma, you must log into the virtual machine, change one script file's permission, and run that script:


     $ vagrant ssh

     $ chmod o+x /home/vagrant/provision/karma.sh

     $ sudo /home/vagrant/provision/karma.sh install


