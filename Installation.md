# tl;dr
```
# windows
pip install fena

# linux
pip3 install fena
```


# Full Setup
This installs all dependencies, and gives you the choice to install optional programs.
This section goes into unnecessarily high amounts of detail on how to install literally everything.
There is a tl;dr for this section too at the bottom of the page.


## Step 0: Access command line
The easiest way to enter command line on Windows is by going to any folder, clicking on the path (below the toolbar) and type `cmd` or `powershell`.
TODO make sure it's ran as administrator
This also automatically sets the current working directory as the folder you are currently in.
Otherwise, if you have trouble accessing command line, [click here](https://www.pcsteps.com/1675-run-command-complete-list-windows/).


## Step 1: Dependencies
Fena requires Python 3.6 or higher.

### Method 1: Chocolatey (recommended)
To install chocolatey, go to [this url](https://chocolatey.org/docs/installation) and enter whatever they give you in command line.
Using chocolatey, you can install python by entering the following in command line:
```
choco install -y python
```

### Method 2: Manually
You can install python 3.6 [here](https://www.python.org/downloads/).
Make sure you download `pip` if you use this method.
Downloading `pip` should be the default setting when downloading this.


## Step 2: Fena
Run the following in command line:
* Windows:
```
pip install fena
```

* Linux:
```
pip3 install fena
```



## Step 3: Optional programs
If you're completely new to programming, you might not have a good text editor or IDE (Integrated Development Environment).
I recommend Notepad++ as a general purpose text editor and VSCode as an IDE (it's technically a general purpose text editor, but it can be extended enough to be close enough to an IDE).
Notepad++ is simply a better version of notepad, and VSCode is an IDE that has support for many languages by plugin makers (including mcfunctions).
Both are 100% free and open source.

Otherwise, I would recommend [neovim](https://neovim.io/) or [spacemacs](http://spacemacs.org/).
If you're actually insane, plain [GNU Emacs](https://www.gnu.org/software/emacs/) is the choice for you.

### Method 1: Chocolatey (recommended)
Run the following in command line:
```
choco install -y notepadplusplus vscode
```

### Method 2: Manually
You can install Notepad++ [here](https://notepad-plus-plus.org/download/v7.5.6.html).
You can install vscode [here](https://code.visualstudio.com/download).


# Full Setup tl;dr with chocolatey
```
# install chocolatey through https://chocolatey.org/docs/installation

# Fena requires python 3.6+
choco install -y python

# windows
pip install fena

# linux
pip3 install fena

# Optional downloads
choco install -y notepadplusplus vscode
```


# Sources for chocolatey
Here are the packages I refer to when installing using chocolatey.
* Python: [click here](https://chocolatey.org/packages/python/3.6.5)
* Notepad++: [click here](https://chocolatey.org/packages/notepadplusplus)
* VSCode: [click here](https://chocolatey.org/packages/vscode)

