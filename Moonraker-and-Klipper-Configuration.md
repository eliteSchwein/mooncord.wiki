#### Configure Moonraker Update manager

put this into your moonraker.conf

    [update_manager client MoonCord]
    type: git_repo
    path: /home/pi/mooncord
    origin: https://github.com/eliteschwein/mooncord.git
    install_script: scripts/install.sh
    enable_node_updates: True

#### Configure Klipper Response Feature (needed for Broadcast and Timelapse Feature, should be auto installed via installer script)

    [respond]
    default_type: command