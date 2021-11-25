###Instal panthomjs globally -g
````
yum list installed | grep "panthom" 
yum list installed | grep "bz" 


$ sudo yum install glibc fontconfig freetype freetype-devel fontconfig-devel wget bzip2
$ wget https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-2.1.1-linux-x86_64.tar.bz2
$ tar xvjf phantomjs-2.1.1-linux-x86_64.tar.bz2 -C /usr/local/share/  /usr/local/share/
$ tar xvjf phantomjs-2.1.1-linux-x86_64.tar.bz2 -C /usr/local/share/
$ sudo tar xvjf phantomjs-2.1.1-linux-x86_64.tar.bz2 -C /usr/local/share/
$ ln -sf /usr/local/share/phantomjs-2.1.1-linux-x86_64/bin/phantomjs /usr/local/bin
$ sudo ln -sf /usr/local/share/phantomjs-2.1.1-linux-x86_64/bin/phantomjs /usr/local/bin

or  sudo ln -sf /usr/local/share/phantomjs-2.1.1-linux-x86_64/bin/phantomjs-prebuilt /usr/local/bin

$ phantomjs --version
$ phantomjs helloworld.js
 
 sudo phantomjs helloworld.js
 sudo npm install phantomjs-prebuilt -g --force





````

````
cd ~/directory/   ##where node_modules is there

mv node_modules junk/         ##remove node_modules     
cd ~/directory/

sudo npm install phantomjs-prebuilt -g --force
  
###got error like permission denied, so change permision of panthomjs library /tmp/panthomjs


````