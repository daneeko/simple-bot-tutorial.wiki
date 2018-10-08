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
So, now you can test it to make sure it works. Does it work? Good! You can move on to the next page.
