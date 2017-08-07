This page is intended to introduce the very fundamentals of CCU.

### Table of Contents
* [Notepad++ vs Sublime](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Hello-World#notepad-vs-sublime)
* [Making the CCU File](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Hello-World#making-the-ccu-file)
* [Config File](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Hello-World#config-file)
* [Running CCU](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Hello-World#running-ccu)
* [Basic Troubleshooting](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/wiki/Hello-World#basic-troubleshooting)

## Notepad++
I have no idea how to use pretty much any other text editor other than Notepad++ (NPP), but what I do know is that there's a NPP language file named 'CCU.xml' that you can import into NPP. To do that, do the following:
```
Language --> Define your language... --> Import... --> [Select CCU.xml]
Exit out --> Define your language... --> Click on CCU at the very bottom
```

## Making the CCU File
Make a file named '**HelloWorld.ccu**' literally anywhere, and paste the following in:
```
OPTIONS:
	coordsOption ~5 ~5 ~5
	parseOption true
	commandOption true
	combinerOption true

GROUP {Grp_HelloWorld}:
	say Hello World!
```

(Make sure you save. That's sort of important lol)

## Config File
The config file is named `CCU.ini`. You should see it as soon as you open the CCU folder. Open that baby up.

The main variables to focus on is `regFilePath` and `mcVersion`. If you are using version 1.10.x, set mcVersion as '1'. If you are using version 1.11.x, set mcVersion  as '2'. If you are using version 1.12.x, set mcVersion  as '3'. Set regFilePath as the full file path to 'HelloWorld.ccu'

Oh also, save the file. Yeah. Do that.

> #### Note for NPP Users
> You can right click the file tab and select 'Full File Path to Clipboard' to paste the file path in.

## Running CCU
Double-click 'CCU_Pause.bat'. If the message 'Successfully compiled the file [FileName]' appears, then everything was done correctly! If not...

## Basic Troubleshooting
* Double check that everything was entered correctly
* If an error popped up starting with 'ERROR: ', try to follow that to the source of the problem
* If an error popped up as either 'UNKNOWN ERROR: ' or something along the lines of 'Exception in thread "main"', report that [here](https://github.com/Aquafina-water-bottle/Command-Compiler-Unlimited/issues) with the full config file and ccu file.
* Ask me for help (links will be provided in the future because I didn't make anything for this yet @_@)