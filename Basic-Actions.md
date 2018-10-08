Now that you have successfully connected your bot, it's time to make it do stuff!
# Receiving and Sending #
First we need to make it detect the message and its type. The best, and most compact way to do it is with a switch-case.
(Remember, do it in the OnMessage Method!)
```C#
switch (m.Type)
{
}
```
There are alot of things you can receive and send with your bot, I suggest you view them all [here.](https://github.com/capasha/EverybodyEditsProtocoll) So, lets say you want to make the bot say something upon joining the world. For that, we'll first need to add a case for `init`, and make it send `init2`.
```C#
case "init":
    conn.Send("init2");
    break;
```
`init` begins the joining process, and when its finished it sends `init2`, so we need a case for that. Like already shown, for pretty much every action you want the bot to perform, you begin it with `conn.Send` and the type of message you wanna send in quotation marks.
```C#
case "init2":
    conn.Send("say", "Hello world!");
    break;
```
There you go! Thats some of the basics of botting that you probably wanted to know about. The following pages will be about slightly more complicated stuff :stuck_out_tongue: 
