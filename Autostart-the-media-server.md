Wouldn't it be nice if you could just turn on your computer and have your media server up and running? Well, there are many ways to do this in Linux depending on your setup. I'll list here the ones that have proven useful for me.

If you want to start it with a special configuration file, bash scripts make it easier, you could use something like this:

```
!# /usr/bin/bash

cd /path/to/exe
./MediaServer conf.json &
```

## Using /etc/profile.d scripts

During boot all scripts in `/etc/profile.d` are executed, regardless of the permissions your scripts has. If you put your script here, it will be executed instantly. I don't know if this is the right place for something like an HTTP server. since the directory is mostly used for scripts that setup environmental variables. Also , I'm not sure which user is the one running the server, but at least it doesn't seem to be root.

## Using GNOME

You can use `.desktop` files to tell GNOME what apps to run when it starts. If you don't know how to create one, you can use this:

```
[Desktop Entry]
Type=Application
Exec=/path/to/script
Hidden=false
X-GNOME-Autostart-enabled=true
Name=Media Server
Comment=HTTP Server for streaming videos over local network
```

Now just put this file in `~/.config/autostart/` and next time you log in to GNOME your media server will start as well. I like this approach because the server will run only when a particular user is active. Which means that I could create a new user with less privileges (only read and execute for better security) and log in with it when I want to watch stuff. No need to run the server when I'm using other user doing serious work. 