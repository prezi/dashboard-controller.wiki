This description assumes, that you have followed [this](https://github.com/prezi/dashboard-controller/wiki/Setting-Up-a-New-Raspberry-Pi) description about how to set up a Pi, and your device automatically loads the GUI.

# Install chromium

    sudo apt-get update
    sudo apt-get install chromium

# Get the binary

Create the directory and move to there

    mkdir -p ~/dashboard-controller/bin
    cd ~/dashboard-controller/bin

Get the binary from the master

    curl [master IP/domain]:[master port - 5000 by default]/get_slave_binary -X GET > slave
eg:

    curl 10.0.1.214:5000/get_slave_binary -X GET > slave

# Set the path

This step is optional but this way it’s easier to continue

    export PATH=$PATH:$HOME/dashboard-controller/bin

(Note this is a temporary setting, by closing the terminal window your setting will be lost.
If you want to make it permanent, put it in the end of the “~/.profile” file)

# Run the slave
[reference]

# Make the slave start automatically on system startup

open the GUI-s autostart file to edit:

    sudo nano /etc/xdg/lxsession/LXDE/autostart

After the initial comments (lines beginning with '#') add the following lines

    # Auto-run slave
    @slave [parameters]

if you installed it globally or

    # Auto-run slave
    @path/to/slave/slave [parameters]

If you want to run it with full path