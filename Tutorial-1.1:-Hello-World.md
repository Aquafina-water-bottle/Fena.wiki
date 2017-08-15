Tutorial 1.1: Hello World

### Table of Contents
* [Making the CCU File](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Hello-World#making-the-ccu-file)
* [Config File](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Hello-World#config-file)
* [Running CCU](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Hello-World#running-ccu)
* [Basic Troubleshooting](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Hello-World#basic-troubleshooting)

## Making the CCU File
To start things off, let's make a file named `Hello_World.ccu`. Make it literally anywhere, and paste the following in (and save):
```
OPTIONS:
	parseOption true
	commandOption true
	combinerOption true

GROUP {Grp_HelloWorld}:
	say Hello World!
```

## Config File
The variable `regFilePath` specifies the file path to the document the program intends to compile. Put this as the full file path to `Hello_World.ccu`. An example of what this looks like is `regFilePath=C:\Users\Austin\Documents\Austin\CCU Events\Other\Hello_World.ccu`.

> #### Note for NPP Users
> You can right click the file tab and select 'Full File Path to Clipboard' to copy the file path in.

The downloaded config folder defaults to 1.12, so if you are using that, the following part of this section can be ignored.
If you are using 1.10, click [here](https://pastebin.com/raw/mtbe5FLG) and if you're using 1.11, click [here](https://pastebin.com/raw/tAGNpkxg). Copy the text found in the link and replace all the text in the *Minecraft options** section (at the very bottom) with it.

## Running CCU
Double-click `CCU.bat`. If the message 'Successfully compiled the file [FileName]' appears, then everything was done correctly! If not...

## Basic Troubleshooting
* Double check that everything was entered correctly
* If an error popped up starting with 'ERROR: ', try to follow that to the source of the problem
* If an error popped up as either 'UNKNOWN ERROR: ' or something along the lines of 'Exception in thread "main"', report that [here](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/issues) with the full config file and ccu file.
* If literally anything doesn't make sense, feel free to contact me [here](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/issues) with any issue you're having