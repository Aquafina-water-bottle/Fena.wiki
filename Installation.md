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
See [[this page|Terminology#accessing-cmd]] on how to access command line.
Make sure that you are in administrator mode (if you're planning on installing using chocolatey).

## Step 1: Dependencies
Fena requires Python 3.6 or higher.

### Method 1: Chocolatey (recommended)
```
choco install -y python
```

### Method 2: Manually
You can install python 3.6+ [here](https://www.python.org/downloads/).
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
If you're actually insane and want to spend lots of quality time with your text editor, plain [GNU Emacs](https://www.gnu.org/software/emacs/) is the choice for you.

### Method 1: Chocolatey (recommended)
Run the following in command line:
```
choco install -y notepadplusplus vscode
```

### Method 2: Manually
You can install Notepad++ [here](https://notepad-plus-plus.org/download/v7.5.6.html).
You can install vscode [here](https://code.visualstudio.com/download).


## Step 4: Developer Downloads for Contributing
If you want to contribute, you would need git, git flow and a test event server.

### Ubuntu
```
sudo apt install git git-flow
```

### Windows method 1: Chocolatey (recommended)
```
choco install -y git
```

### Windows method 2: Manually
You can install git bash [here](https://git-scm.com/downloads)
```
choco install -y git
```

To download the test event server, you can do a simple git clone command:
```
LOL TODO BECAUSE I NEED TO UPLOAD THE DAMN FILES
```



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


# Developer downloads

# git and git flow
# windows (only downloading git because git flow should already come with git bash for windows)
choco install git
# linux
sudo apt install git git-flow

# cloning the event server
# PASS
```


# Sources for chocolatey
Here are the packages I refer to when installing using chocolatey.
* Python: [click here](https://chocolatey.org/packages/python/3.6.5)
* Notepad++: [click here](https://chocolatey.org/packages/notepadplusplus)
* VSCode: [click here](https://chocolatey.org/packages/vscode)
* Git: [click here](https://chocolatey.org/packages/git)

