# Getting the Lyrabar wallet client

If you want a precompiled wallet binaries, download latest binaries for your system from:
`https://github.com/Lyrabar/Lyrabar/releases/`

If using Windows, get `lyrabar-0.9.1-win32.rar`, unpack with WinRAR anywhere you want and run it.

If using Linux, choose one of the releases for your arch (i386, amd64) if want precompiled binaries.

If compiling own, follow the compilation guide

Important note to Linux users!
If You're unable to compile and decide to use a precompiled binary:
Wallet uses GLIBCXX version 3.4.20 and later, make sure you have latest version of the `libstdc++6` package from repositories if using Debian / Ubuntu based GNU/Linux distributions. This library is not statically compiled in the binaries.
GLIBCXX version can be checked with a command, outputs all the supported versions, latest is shown at bottom:
Without quotes and guide markings, for example on 64bit system,<br>
`"strings /usr/lib64/libstdc++.so.6 | grep GLIBCXX"`
(A Tip; press tab after writing letters "lib" in directory name to show all directories in `/usr` directory starting with letters `lib` and complete by writing right arch directory name of system you are running, i386 systems might have name like `lib/` `libx32/` or `lib64/`)
If you are having at least GLIBCXX ver. 3.4.20, the wallet runs on first try, otherwise it returns a error.

Go to home folder, create a directory, unpack tarball package and run:<br>
`cd ~/`<br>
`mkdir -p lyrabar`<br>
`cd lyrabar`<br>
`tar -xvf lyrabar-0.9.1-(arch).tar`<br>
`./lyrabar-qt (or daemon lyrabard)`<br>

Wallet can be run from graphical side with executing the Lyrabar-qt (with terminal or terminal background) or launched from terminal by issuing a command `./lyrabar-qt` in directory where binaries is extracted in.