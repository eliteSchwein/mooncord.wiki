in the mooncord directory execute

    git checkout dev

and for the automatic Moonraker Update Manager

    [update_manager client MoonCord]
    type: git_repo
    path: /home/pi/mooncord
    primary_branch: dev
    origin: https://github.com/eliteschwein/mooncord.git
    install_script: scripts/install.sh
    enable_node_updates: True