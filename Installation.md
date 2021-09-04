#### Install Git first

    sudo apt update
    sudo apt upgrade
    sudo apt install git

#### Install MoonCord and its Dependencies

    cd ~/
    git clone https://github.com/eliteSchwein/mooncord.git
    cd ~/mooncord
    bash scripts/install.sh

The installer will use /home/pi/klipper_config as default config path.

You can add a Suffix to the Service Name with:

    bash scripts/install.sh --service_suffix=SUFFIX

And you can change the Config Path, please use a absolute Path:

    bash scripts/install.sh --config_path=/THIS/IS/A/EXAMPLE/PATH

You can also use both arguments on the same time:

    bash scripts/install.sh --service_suffix=SUFFIX --config_path=/THIS/IS/A/EXAMPLE/PATH
    