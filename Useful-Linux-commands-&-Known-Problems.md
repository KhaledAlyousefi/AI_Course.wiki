```
#!bash

# upload: local -> remote
scp local_file kalyouse@gpu1.xxxx.edu:~/workspace/ipython

# download: remote -> local
scp kalyouse@gpu1.xxxx.edu:~/workspace/ipython/SpeedTest.ipynb . 

# Move files between servers:
scp SpeedTest.ipynb kalyouse@gpu1.xxxx.edu:/home/kalyouse/workspace/ipython

# Git reset all local changes:
git reset --hard

# Build for xcode
mkdir xbuild | cd xbuild/
cmake .. -G Xcode
open .


# Passwordless:
# Run this command if you did not generate keys before, on the local machine:
ssh-keygen -t rsa
# Enter -> Enter -> Enter
# Then
ssh kalyouse@gpu1.xxxx.edu mkdir -p .ssh
cat ~/.ssh/id_rsa.pub | ssh kalyouse@gpu1.xxxx.edu 'cat >> .ssh/authorized_keys'
ssh kalyouse@gpu1.xxxx.edu "chmod 700 .ssh; chmod 640 .ssh/authorized_keys"


# Mac OS X Terminal can become slow to launch over time, but there’s an easy solution to speed it up again, by removing the log files:
sudo rm -rf /private/var/log/asl/*.asl


# Make a Linux aliases:
# 1. add those lines to ~/.bashrc file
if [ -f ~/.bash_aliases ]; then
. ~/.bash_aliases
fi

# 2. add your aliases to this file ~/.bash_aliases, like this one for example:
alias nv='nvidia-smi'
alias ls='ls -lh  --color=auto'

# 3. update aliases every time you edit them:
source ~/.bashrc

# You can add alias later by running this command:
echo "alias c='docker container ls --all'" >> ~/.bash_aliases && source ~/.bashrc
```

# Known Problems #

## python error: `missing package _tkinter` ##
Most probably caused by matplotlib. matplotlib usually uses tkinter as a backend.

Solutions: there are many solutions:

- install python3-tk package from apt-get or pip. Update apt-get if required.

- Change matplotlib backend by running:

```
#!python
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
``` 
- Do not use matplotlib :)
