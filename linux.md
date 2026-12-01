# Ubuntu 26.04.1 LTS

## Installation and setup

```
sudo apt update
```

```
sudo apt upgrade
```

Install Google Chrome:

```
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
```

```
cd ~/Downloads
```

```
sudo apt install ./google-chrome-stable_current_amd64.deb
```

Install `git` from the official web site:

```
sudo apt-get install git
```

```
sudo add-apt-repository ppa:git-core/ppa
```

```
sudo apt update; sudo apt install git
```

```
git -v
```

Install `.deb` packages via dpkg (VS Code):

```
sudo dpkg -i path-to-the-package.deb
```

## Hotkeys and Commands

| Hotkey           | Description           |
| :--------------- | :-------------------- |
| Ctrl + D         | hide all windows      |
| Ctrl + Alt + T   | open terminal         |
| Ctrl + Shift + T | open new terminal tab |

| Command        | Description                          |
| :------------- | :----------------------------------- |
| lsb_release -a | get os version                       |
| hostnamectl    | system summary, including OS version |
| passwd         | change system password               |

## Other

Backgrounds located in `/usr/share/backgrounds`

Fix error [Error mounting /dev/sdc1 at /media/rob/ Elements: wrong fs type, bad option, bad superblock on dev/sdc1, missing codepage or helper program, or other error.](https://askubuntu.com/questions/1520035/wrong-fs-type-bad-option-bad-superblock-on-dev-sdc1-missing-codepage-or-helpe):

```
sudo ntfsfix -b -d /dev/sdc1
```
