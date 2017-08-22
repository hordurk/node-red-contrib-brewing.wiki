### update system
sudo apt-get update && sudo apt-get dist-upgrade

### install node red
    bash <(curl -sL https://raw.githubusercontent.com/node-red/raspbian-deb-package/master/resources/update-nodejs-and-nodered)

### install dependencies
    sudo apt-get -y install git bluetooth bluez libbluetooth-dev libudev-dev

### verify that tilt is visible
    sudo hcitool lescan
You should see your tilt in the list.

### install node-red as system service
    sudo systemctl enable nodered.service
    sudo systemctl start nodered.service

### install brewing nodes
    cd ~/.node-red && npm install https://github.com/hordurk/node-red-contrib-brewing.git

### restart node-red
    sudo systemctl restart nodered.service