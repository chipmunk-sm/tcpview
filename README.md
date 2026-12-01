# TcpView For Linux

## Graphical network connections viewer for Linux

<a href="https://www.buymeacoffee.com/chipmunksm" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" style="height: 60px !important;width: 217px !important;" ></a>

[![build](https://github.com/chipmunk-sm/tcpview/actions/workflows/build.yml/badge.svg)](https://github.com/chipmunk-sm/tcpview/actions/workflows/build.yml)

### To get the last release version, please use the PPA:
https://launchpad.net/~chipmunk.sm/+archive/ubuntu/ppa

```bash
$ sudo add-apt-repository ppa:chipmunk.sm/ppa
$ sudo apt-get update
$ sudo apt-get install tcpview
```

## Debian packages (.deb)
https://launchpad.net/~chipmunk.sm/+archive/ubuntu/ppa/+packages

Home page:

https://github.com/chipmunk-sm/tcpview


![screen](https://user-images.githubusercontent.com/29524958/118386224-7e994e00-b605-11eb-8a24-2feef8a62815.png)

![screenshot_201708111](https://user-images.githubusercontent.com/29524958/29194415-231f2b9e-7e32-11e7-8c94-8eac6ea0bf98.png)


## Description
TcpView For Linux. Graphical network connections viewer for Linux.
```
Show processes – Display the path of the executable process.  (Password required)
Pause - Stop loading new records
Record - Stop delete old records.
Copy - Copy the data of a row to the clipboard
Save – Export data to a CSV or XML file
Whois - Service gives you the ability to find out the registered domain holder.
*Zoom - ctrl + mouse wheel
```
## How does it work?
### "Base module" 
Read and parse the information available from 
```
    /proc/net/tcp
    /proc/net/udp
    /proc/net/tcp6
    /proc/net/udp6
    /proc/net/raw
    /proc/net/raw6
```
The data used from output is:
```
sl - The number of the line in the output listing.
local_address
rem_address
st - The socket status.
Uid - The ID of the user that owns the socket.
Inode - A cryptic-looking number that identifies the socket to the Linux virtual filesystem.
```

### "Root module"
Loop through  /proc/pid/fd/ for collect "inode list" and associated "command line" data

# How to build

TcpView builds with Qt 6 or Qt 5. CI checks Qt 6 on Ubuntu 22.04, 24.04, 26.04 and Qt 5 on Ubuntu 20.04, 22.04, 24.04.

## Install the build-dependencies on the host system

Qt 6:

```bash
$ sudo apt-get install build-essential qt6-base-dev uuid-dev
```

Qt 5:

```bash
$ sudo apt-get install build-essential qtbase5-dev qt5-qmake uuid-dev
```

Optionally install `qtcreator` to edit and build the project in the IDE.

## Clone
Open terminal in your preferred folder:

```bash
$ git clone https://github.com/chipmunk-sm/tcpview.git
```

## Build

Either open `tcpview.pro` with Qt Creator for editing and building, or from the terminal.

Qt 6:

```bash
$ cd tcpview
$ qmake6
$ make -j$(nproc)
```

Qt 5:

```bash
$ cd tcpview
$ /usr/lib/qt5/bin/qmake
$ make -j$(nproc)
```

## Run tcpview

```bash
$ ./tcpview
```

# Translation

Use the Qt Linguist tool to translate text

```bash
$ sudo apt-get install qttools5-dev-tools
```

Open tcpview folder with terminal and update translations:

```bash
$ lupdate -no-obsolete -verbose -pro tcpview.pro
```

Open all editable translations:

```bash
$ cd translations
$ linguist language_cs.ts language_de.ts language_es.ts language_fr.ts language_ja.ts language_pl.ts language_ru.ts language_sl.ts language_zh_CN.ts language_zh_TW.ts
$ cd ..
```

And update `.qm` files:

```bash
$ lrelease -removeidentical -compress tcpview.pro
```

Finally, [rebuild tcpview](#how-to-build).

## Adding new translations

Add a new translations `xx.ts` file to tcpview.pro, rebuild tcpview and add your new `xx.qm` to `tcpview.qrc`. Finally [rebuild tcpview](#how-to-build).
