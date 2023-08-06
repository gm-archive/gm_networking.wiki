This example allows to create either Server or Client(s) - but no both at once (however creating `obj_client` while `obj_server` is existing would do it - the only issue would be that both have `Esc` key event, so pressing it destroys both).

## Settings

Settings can be changed in `Scripts > Settings`, however there's isn't much to configure:
- `option_ip` - it's IP to which we connect. `127.0.0.1` by default, which means we're connecting to same machine.
- `option_port` - port on which server would listen. Why `14804` by default? That's inside joke from gmclan.org :)
- `option_player_speed` - default speed of players
- `option_sync_every_frames` - how often send data about player position to server - by default it's `5`. It's best to not send player position data too often, as amount of data which needs to be send grows with every connected player (having 10 players means that each time we get position from one player we gonna send it to other 9, so by default it's 60/5 * 10 * 9 = 1080 stacks of id,x,y data in buffer, plus some additional TCP headers, per second).

## Multiclient options:
To configure how many games is ran at once, go to `Extensions > Multiclient > Multiclient` and change `Number_Of_Clients` option:

![obraz](https://github.com/gmclan-org/gm_networking/assets/524094/d276b576-1fa5-4271-8373-4e542e7f3aee)

By default it's `2`. For example, if you set it to `3`, it's gonna look like this:

![obraz](https://github.com/gmclan-org/gm_networking/assets/524094/b85a3a0b-207c-432f-918b-40407b4cea14)

## Some debug options:
- `option_auto_create_serv_client` - as this example is using MultiClient, it can start more than one `.exe`. With this setting set to `true` instead of showing main menu, it would automatically create Server for first created window, and automatically connect as Client for every other.
- `option_auto_move_window` - same as above, it would move windows to left side of screen, and then each next window would be placed +820 pixels more to right. Having 3-5 clients requires at least 2 monitors, and having even more requires more monitors.

