So, you wanna make some cool bots on your own, huh? Well this is the right place to start!

Before even making anything, you're gonna want to set up the connection.

# Getting started #

Before doing this, you should probably get some basic understanding of C#. I'd recommend using SoloLearn.

I recommend you use Visual Studio Community 2017. Its free, and pretty neat. So, make a new console application (.net framework).
So once you create a project, you're gonna need to reference PlayerIOClient. In the box below, you might find the option "Package Manager Console". Click on that and type in
`Install-Package PlayerIOClient-Signed`, 
and press enter. If done correctly, you'll now have it as a reference. Now to actually use it, add 
`using PlayerIOClient;`
at the very top of your code. Now you can use PlayerIO in your code.

# Connecting #

For the sake of this tutorial, were only gonna use normal authentication from the main site. If you wanna connect via Facebook, ArmorGames, Kongregate or Mousebreaker, I recommend using/reading the source of Rabbit by Decagon/Hexagon [here.](https://github.com/Decagon/Rabbit/tree/master/Auth)

First things first, you're gonna need to declare a connection and a client, between the `class Program` and the `static void Main(string[] args)`, like this:
```C#   
class Program
    {
        public static Connection conn;
        public static Client client;
        static void Main(string[] args) //etc
```
Now, inside the `Main`, you're gonna need to put this code;
```C#
            client = PlayerIO.QuickConnect.SimpleConnect("everybody-edits-su9rn58o40itdbnw69plyw", "YourEmail@gmail.com", "Password", null);
            conn = client.Multiplayer.CreateJoinRoom("WorldIdHere", $"Everybodyedits{client.BigDB.Load("config", "config")["version"]}", true, null, null);
            conn.OnMessage += OnMessage;

            conn.Send("init");
            Console.WriteLine("Connected.");
            Console.Read();
```
It's essentially the entire connection process for the bot, but before testing it, you're gonna have to add the `OnMessage` method. 
```C#
static void OnMessage(object sender, Message m)
{
}
```
Its basically where you'll be doing most of the code, because it's where you'll be receiving messages from EE, but we'll get to that later.
For now, lets make sure your code is correct;
```C#
using PlayerIOClient;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace TutorialBot
{
    class Program
    {
        public static Connection conn;
        public static Client client;
        static void Main(string[] args)
        {
            client = PlayerIO.QuickConnect.SimpleConnect("everybody-edits-su9rn58o40itdbnw69plyw", "YourEmail@gmail.com", "Password", null);
            conn = client.Multiplayer.CreateJoinRoom("WorldIdHere", $"Everybodyedits{client.BigDB.Load("config", "config")["version"]}", true, null, null);
            conn.OnMessage += OnMessage;

            conn.Send("init");
            Console.WriteLine("Connected.");
            Console.Read();
        }
        static void OnMessage(object sender, Message m)
        {
        }
    }
}
```
So, now you can test it to make sure it works. Does it work? Great!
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
There you go! That's some of the basics of botting that you probably wanted to know about. The following stuff will be about slightly more complicated stuff :stuck_out_tongue: 
