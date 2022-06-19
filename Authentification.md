_Note: This is optional_

please add 

      127.0.0.1

or when you installed MoonCord on a other Host then the Klipper, add the remote Host IP Address into the Moonraker Config where the **_trusted_clients_** section is.

Example:

     [authorization]
     trusted_clients:
      127.0.0.1

if you use **force_logins: True** please generate a moonraker api key:

![Generate Token](https://img.eliteschw31n.de/PEBE2/MoxIdIrU53.gif/raw)

And place the API Key in your MoonCord Config:

![MoonCord Moonraker Token](https://img.eliteschw31n.de/PEBE2/fUgAfopA84.png/raw)
