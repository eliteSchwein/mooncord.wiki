#### Configure Moonraker Update manager

put this into your moonraker.conf

    [update_manager client MoonCord]
    type: git_repo
    path: /home/pi/mooncord
    origin: https://github.com/eliteschwein/mooncord.git
    install_script: scripts/install.sh
    enable_node_updates: True

_Restart Moonraker after configurate it_