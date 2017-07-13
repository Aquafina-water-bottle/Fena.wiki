This page is intended to introduce how to use the very fundamentals of CCU.

## Make the damn file
Make a file named '**HelloWorld.ccu**' literally anywhere, and paste the following in (make sure you save):
```
OPTIONS:
	coordsOption ~5 ~5 ~5
	parseOption true
	commandOption true
	combinerOption true

GROUP {Grp_HelloWorld}:
	say Hello World!
```

## Config file
The config file is named `CCU.ini`. You should see it as soon as you open the CCU folder.

asdf will do later