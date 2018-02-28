In AnotherTPA, we support server admins to customize the plugin's message display.

Just open the config.yml in *your server's folder*/plugins/AnotherTPA,

add **under** the cooldown section, add a "lang" section.

and add the following pairs below like this: 

```yml
anothertpa:
    lang:
        no-pending-request: blahblahblah
```
etc.


***

**no-pending-request** (Displays when you don't have any pending request)

**not-player** (Displays when the user is not a player, e.g. You can't use the commands using the console)

**accepted** (Displays when the user's request got accepted)

**denied** (Displays when the user's request got denied)

**illegal-arguments** (Displays when someone used the command wrong)

**not-online** (Displays when the user uses /atpa [player], and the [player] is not online/exist)

**request-full** (Displays when the user's target already have a pending request)

**request-1** (Displays when the player recieves a TP request, message 1, indicating the player got a TP request)

**request-2** (Displays when the player recieves a TP request, message 2, telling how to respond to the request)

**request-success** (Displays when the user successfully send the request)

**accept-after-info** (Displays when the user accepted a request)

**deny-after-info** (Displays when the user denied a request)

**self-tp** (Displays when the user wanted to teleport to himself)