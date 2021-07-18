#### Install Git first

    sudo apt update
    sudo apt upgrade
    sudo apt install git

#### Install MoonCord and its Dependencies

    cd ~/
    git clone https://github.com/eliteSchwein/mooncord.git
    cd ~/mooncord
    bash scripts/install.sh

The installer will ask you for a config directory, the best option is the klipper_config directory, that way you can edit the mooncord config with your prefered webinterface.