## Master

In case you plan to use the Dashboard Controller with a Raspberry Pi and never used it before, we prepared a [simple guide to set up a new Raspberry Pi](https://github.com/prezi/dashboard-controller/wiki/New-Raspberry-Pi). 

#### Add SWAP area:
The build needs some more memory than the Pi has by default. Simply type these to the console and let them do their job.

    sudo mkdir -p /import/nas
    sudo dd if=/dev/zero of=/import/nas/swap bs=1024 count=1048576
    sudo losetup /dev/loop0 /import/nas/swap
    sudo mkswap /dev/loop0 
    sudo swapon /dev/loop0

    run “free -m”

[[images/Raspberry_SWAP_free-m.png]]

and if you can see Swap, it was successful.

####Install mercurial to download the GO sources.

    sudo apt-get update
    sudo apt-get install -y mercurial gcc libc6-dev

You will need [Go](https://golang.org/) installed to run and/or compile the source code. 

    hg clone -u default https://code.google.com/p/go $HOME/go
    cd $HOME/go/src

Choose one of these, ./make.bash without tests, ./all.bash with tests. Both will take some time to finish, around 70 minutes.

    ./make.bash
    ./all.bash

Set the environment variable. Note this is a temporary, by closing the terminal window your setting will be lost.
If you want to make it permanent, put it in the end of the “~/.profile file” You might want to make it permanent if you need to compile the sources more than once

    export PATH=$PATH:$HOME/go/bin

Clone this repository to the machine that will run the master. 

If you would like to use the website with user authentication, install the following dependencies, 

    dashboard-controller$ go get github.com/gorilla/mux
    dashboard-controller$ go get github.com/gorilla/securecookie

or type this to install all dependencies in one step.
   
    dashboard-controller$ go get ./...

and specify the user name and password in a file named user_authentication_data.txt in the directory dashboard-controller/src/website/hash/. user_authentication_data.txt should only contain two lines -- username on the first line, password on the second line. You may refer to user_authentication_data_for_testing.txt as an example. 


You need to build the binaries here, please note that if the master and the slave are on different OS you need to crosscompile, or install go to the slave too.

     dashboard-controller$ go install master
     dashboard-controller$ go install slave

#### Configure user authentication
After you installed master, you should configure the user authentication otherwise the master will fail.
Create a file in the [project folder]/src/website/hash called user_authentication_data.txt which contains the following two lines:

    [website username]
    [website password]

If you want to access them from anywhere add it to the end of the “~/.profile file” by

     export PATH=$PATH:$HOME/dashboard-controller/bin

#### Make the master start automatically on system startup
Open the rc.local file to edit:

     sudo nano /etc/rc.local

After the initial comments (lines beginning with '#') add the following lines

    # Auto run dashboard controller master
    master &

(If the [project folder]/bin is exported in the PATH in the “~/.profile file”)

or 

    # Auto run dashboard controller master
    ./home/pi/dashboard-controller/bin/master/master &

You can check if the setup was successful by rebooting the system, and in a terminal window run 

    pidof master 

This command should return the process number of the master. At this point, you will be able to access the master website on the same device at http://localhost:5000/ -- replace "localhost" with the device's IP address to access the website from other devices on the same local area network. Other deployment options are left up to the user. 
Disabling the graphical interface might worth consideration as it takes lots of resources. You can disable it anytime by running 

    sudo raspi-config

and choose the third option 3. Enable Boot Desktop.. and choose 1. Console Text console, requiring login (default)

## Slave
This description assumes, that you have followed [this](https://github.com/prezi/dashboard-controller/wiki/Setting-Up-a-New-Raspberry-Pi) description about how to set up a Pi, and your device automatically loads the GUI.

### Install dependencies and get the binary

#### Install chromium

    sudo apt-get update
    sudo apt-get install chromium

#### Get the binary

Create the directory and move to there

    mkdir -p ~/dashboard-controller/bin
    cd ~/dashboard-controller/bin

Get the binary from the master

    curl [master IP/domain]:[master port - 5000 by default]/get_slave_binary -X GET > slave
eg:

    curl 10.0.1.214:5000/get_slave_binary -X GET > slave

#### Make it executable

    chmod +x slave

#### Set the path

This step is optional but this way it’s easier to continue

    export PATH=$PATH:$HOME/dashboard-controller/bin

(Note this is a temporary setting, by closing the terminal window your setting will be lost.
If you want to make it permanent, put it in the end of the “~/.profile” file)

### Run the slave

You can run the executable with a specified slave name and master IP address. 
 
    slave [flag arguments]

#### Slave flag arguments


* **-slaveName**

With this flag you can set the desired name for the slave. If you don't add this flag, the default slave name is "SLAVE NAME UNSPECIFIED". If you want to use spaces, don't forget to put the name between quotes.

* **-port**

With this flag you can set the slave output port. Normally you don't need to change this. The default value is 8080.

* **-masterIP**

With this flag, specify the IP address of master. The default value is localhost.

* **-masterPort**

With this flag, specify the port number of master. The default port number is 5000.

Example usage:

    slave -slaveName="Main Lobby" -port=9999 -masterIP=10.0.0.195 -masterPort=9090
    
The slave will automatically map itself to the master and periodically emit heartbeats to the master. If the slave's heartbeats do not reach the master for some period of the time, the master will mark the slave as dead and remove it from the map of available slaves. 

#### Make the slave start automatically on system startup

open the GUI-s autostart file to edit:

    sudo nano /etc/xdg/lxsession/LXDE/autostart

Comment out all preset function calls (they begin with @). We don't need them and disabling them makes the system faster.
Add the following lines to the end of the file:

    # Auto-run slave
    @slave [flag arguments]

if you installed it globally or

    # Auto-run slave
    @path/to/slave/slave [flag arguments]

If you want to run it with full path.

#### Make the slave start automatically on system startup with logging

In this part it gets a little bit trickier. If you want to see the logs in a file, you have to redirect it, but you cannot do it in the LXDE autostart file, therefore we recommend a workaround and use a wrapper bash script.

Create a bash file (let's call it slave_startup.sh) in the project root folder.
Add the following lines:

    #! /bin/bash
    
    [slave path/]slave [flag arguments] > [path/to/logfile] 2>&1 &

An example file:

    #! /bin/bash
    
    /home/pi/dashboard-controller/bin/slave -slaveName="local slave" > /home/pi/dashboard-controller/slave_log.txt 2>&1 &

In the next step make it executable with `chmod +x slave_startup.sh`. Open the LXDE autostart file with `sudo nano /etc/xdg/lxsession/LXDE/autostart`. Comment out every line beginning with a @ by putting a # in the beginning of the line.
Add a new line where you call the newly created bash script:

    ./[path/to/the/script]/slave_autostart.sh

An example file:

    #@lxpanel --profile LXDE
    #@pcmanfm --desktop --profile LXDE
    #@xscreensaver -no-splash
    sh /home/pi/dashboard-controller/slave_startup.sh