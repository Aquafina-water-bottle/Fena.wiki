**NOTE: This 1.13 section is a super incomplete tutorial that will not be updated until I get Fena 1.13 working**

# Preamble, Setup & Beginners guide for Python
This is a mix combo tutorial of Minecraft 1.13 commands and this Fena language (currently for 1.12)
    designed for the event team in the Minecraft division of Edgegamer's Organization.
However, if you have literally no idea what this "Edgegamers" thing is, this might still be useful for you.

## Preamble
I will try to explain anything and everything, so that if all you know about computers is saving files, you should be able to understand this.
Keep in mind that this is a generally complex tutorial with lots of information packed into each lesson.
I believe that even if you are a child, that simply means you are an inexperienced adult.
Complex ideas explained in the correct context and in the correct way should be able to be understood by any toddler as long as this builds from a well known foundation.

This tutorial is designed to go over the fundamentals of commands.
This is not supposed to teach you literally everything about commands.
It's practically impossible to cram all of that knowledge into 5 small lessons, and I don't even know a good portion of it.
Instead, it is much better to know where to find information when you need it rather than knowing all of the information at hand.
Although it is generally nice to know information off hand, that generally comes only from practice, not from memorization.

Talking about knowing where to get information from, I would recommend the Minecraft Commands discord.
Their invite link should be found under "External Links" in the sidebar.
The helpers in that discord practically know everything since the discord contains some of the most dedicated Minecraft community members on the technical side of things.
Not only are there the moderators of the vastly insane bug list for minecraft, but people like Dinnerbone occasionally pops in and talks to the members.

Another thing is that you should have a goal before you read any of the tutorial.
If you are reading this, not part of the JET group and do not have any specific goal in mind, I'll make one up: Recreate eGO's "Anvil Drop" from the ground up.
Here is what "Anvil Drop" is in a nutshell:
* A layer of anvils are summoned about 12 blocks above the player's head
* This layer of anvils have some percentage of air, so it may look something like this: TODO include screenshot
* Your goal is to be the last person alive.

If you're reading this and you are part of eGO, you must be wondering: Why the hell am I teaching you 1.13 commands when the server is in 1.12?
This is because I believe in learning things the hard way. 1.13 changes the syntax of commands greatly and generally for the better.
I want to introduce you to the future, and then downgrade that to 1.12 when transfering it to the events server.

Finally, the concept of minimum viable product is very important for the following lessons.
The best explanation of minimum viable product that I found is Extra Credit's video [here](https://youtu.be/UvCri1tqIxQ).
However, it generally means what you think it does: What the minimum requirements are for there to be a functioning system.
This concept is super important when dealing with the creation of literally any event, since it forces you to focus on what actually has to be created and not just the extras
    that can be created.

# Required downloads / Prerequisites:
You must have Minecraft (Java Edition) for 1.13 (Aquatic Update), which is currently in prerelease status.
If you don't know how to install a prerelease, feel free to look at this video [here](https://youtu.be/mYucCbx0K54?t=6m14s) (6m 14s if it doesn't auto-redirect to the time).

This tutorial has a supplementary map that is expected to be used along side of this tutorial.
The download link for said map is here: TODO.

As said in the "What this is" section, this is also very much Fena related.
Fena is a minecraft-specific preprocessor built on top of the general purpose pyexpander, which allows you to insert literal python code into the program.
The installation page for Fena can be found here TODO: link
The installation page also includes suggestions for text editors.
Just keep in mind that if you don't download any text editor and want to use the default notepad program, you're going to have a bad time.

If you are planning on learning Fena, you must recognize that Python is a major aspect to this program.
Python is a general purpose programming language that is very well suited for introducing anyone to programming, because it reads like very strict english.
I personally am not well versed enough in Python to give my own good tutorial, so instead, I recommend "A Byte of Python".
For each of the following, I will assign a few pages from this free online textbook as further supplementary material.
I highly recommend actually going through this textbook over a good period of time (or at least following the assigned lessons)
    because cramming is generally not the best idea especially for long term knowledge.

# Some general formatting
The following format will be a huge block of code text.
This is simply used to show examples and their output purely in code.
This normally isn't used because examples should be built in to the map.

The syntax is as follows:
* Anything after a `> ` is ran as the player
* Anything after a `# ` is simply a comment that isn't part of the actual output
* Anything without `> ` right after something ran by the player is the output of the command
* Example:
```
# The following isn't a command, but it is simply a text message saying "Hello"
> Hello
<french_man> Hello

# An actual command to give invisiblity to yourself for 100 seconds without particle effects
> /effect give @s minecraft:invisibility 100 0 true
Applied effect Invisibility to french_man
```

