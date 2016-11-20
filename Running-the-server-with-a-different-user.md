If you value your files, it would be best to execute the server with an user that doesn't have permissions to delete them, let alone modify them. 

Suppose Bob has a bunch of videos he wants to serve. Bob keeps all his videos in `/home/bob/Videos`. Since he owns that directory he has permissions to read, write and execute. If Bob runs the server with his user, and there is a fatal exploit in the server, or Go, that could delete videos, he's well... fucked. (This should never, ever happen, but if you are the really paranoid kind of guy keep on reading).

To prevent this, bob creates a new user, called `server` using this command.

```
useradd -m server
passwd server
```

The `m` flag is used to create a home dir for the new user, You may or may not want to create it. Then the `passwd` command sets the password for the new user.

Every directory belongs to a group. The `/home/bob/Videos` belongs to a group named `bob` because when an user is created, its home dir is created for a group with the same name. By default there is only one member in this group. You can guess who. Groups are useful for setting permissions. Because `server` is special, we will add it to the group `bob` with this command:

```
gpasswd -a server bob
```

Now `server` is a member of `bob`, but we're not done just yet! the user `bob` has permissions to do anything in `/home/bob/Videos`, the other members of group `bob` may not necessarily have this privilege. So what we need to do is make this directory, readable, executable by members of group `bob` but not `writeable` by them. the only one that should be able to write is the user `bob`. To do that we use `chmod`:

```
chmod 750 /home/bob/Videos
```

What does 750 mean? you may ask. Those are unix permissions and to understand them it's neccessary to break it down.

- 7 - The owner, user `bob` can read, write and execute (4 + 2 + 1)
- 5 - The other members of group `bob`, can read and execute (4 + 1)
- 0 - The other users which are not in group `bob` can't do anything (get lost losers!)

But wait a minute! This makes `/home/bob/Videos` accessible to `server` but if any parent directories are not accessible, it is useless. To make `/home/bob/Videos` readable and executable by `server`, then `/home/bob/` must be readable and executable as well. So we use the same `chmod` command:


```
chmod 750 /home/bob
```

Now the user `server` can get an executable and run the media server with a configuration file that scans `/home/bob/Videos` in a secure way, that will never ever modify your files because they are now under the protection of the OS. 

Please note that currently there is a bug, that if any specified directory declared in the configuration file contains a directory that is not readable and executable, instead of skipping it, it stops scanning, resulting in many videos getting lost. Please make sure that all your directories have this permissions.


 