#### Configure Moonraker Update manager

put this into your moonraker.conf

    [update_manager client MoonCord]
    type: git_repo
    path: /home/pi/mooncord
    origin: https://github.com/eliteschwein/mooncord.git
    install_script: scripts/install.sh
    enable_node_updates: True

#### Configure Klipper Response Feature (needed for Broadcast and Timelapse Feature)

    [respond]
    default_type: command

_Restart Klipper and Moonraker after configurate it_