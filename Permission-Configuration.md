_Hint: use the /getuserid command to get the ID from a User._

```json
"permission": {
        "controllers": {},
        "botadmins": {},
        "selections": {},
        "buttons": {},
        "commands": {},
        "modals": {}
},
```
- controller: Configure Bot Controllers, this will enable nearly all Commands and Upload via DM.
- botadmins: Configure Bot Admins to allow more access then a normal user, please use the /admin command for that.
- selections: Configure the Permissions for each Selection, default: [here](https://github.com/eliteSchwein/mooncord/wiki/Permissions)
- buttons: Configure the Permissions for each Button, default: [here](https://github.com/eliteSchwein/mooncord/wiki/Permissions)
- commands: Configure the Permissions for each Command, default: [here](https://github.com/eliteSchwein/mooncord/wiki/Permissions)
- modals: Configure the Permissions for each Modal, default: [here](https://github.com/eliteSchwein/mooncord/wiki/Permissions)

### Controllers
```json
"controllers": {
       "roles": "",
       "users": ""
},
```
- roles: add roles as controller
- users: add users as controller

_You can use a String (as example "283708074408017920") for a single user/role, or a Number (as example 283708074408017920)._
_For multiple user/roles please use an array (as example [ "283708074408017920", 283708074408017920 ])_

### Bot Admins
```json
"botadmins": {
       "_comment": "this Section is managed by the /admin command",
       "roles": [],
       "users": []
},
```
- _comment: ignore that, its unused
- users: add users as botadmins
- roles: add roles as botadmins

_Please use the /admin command for this, but if you want to enter the user manuelly, please put the user/role id in a array and only as number_
_as example [ 283708074408017920, 283708074408017920 ]_

### Button, Selection, Reaction & Modals
This is for
- selections
- buttons
- modals

```json
"exclude_objects": {
       "command_assign": "printjob",
       "botadmin": true,
       "guildadmin": false,
       "users": [],
       "roles": []
},
```

defaults [here](https://github.com/eliteSchwein/mooncord/blob/master/scripts/mooncord_full.json)

- command_assign: use permissions of a command, this will disable the other options
- botadmin: allow the interaction for bot admins
- guildadmin: allow the interaction for server admins
- users: allow specific users for the interaction, note if its set to "*" it will allow everyone
- roles: allow specific roles for the interaction

_Please put the user/role id in a array and only as number_
_as example [ 283708074408017920, 283708074408017920 ]_

This is for
- commands


### Command
```json
"admin": {
      "botadmin": false,
      "guildadmin": false,
      "users": [],
      "roles": []
},
```

- botadmin: allow the interaction for bot admins
- guildadmin: allow the interaction for server admins
- users: allow specific users for the interaction, note if its set to "*" it will allow everyone
- roles: allow specific roles for the interaction

_Please put the user/role id in a array and only as number_
_as example [ 283708074408017920, 283708074408017920 ]_