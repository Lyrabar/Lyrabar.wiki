# Getting the Lyrabar wallet client

If you want a precompiled wallet binaries, download latest binaries for your system from:
https://github.com/Lyrabar/Lyrabar/releases/

If using Windows, get Lyrabar-0.9.1-win32.rar, unpack with WinRAR anywhere you want and run it.

If using Linux, choose one of the releases for your arch (i386, amd64).

Important note to Linux users!
If You're unable to compile and decide to use a precompiled binary:
Wallet uses GLIBCXX version 3.4.20 and later, make sure you have latest version of the "libstdc++6" package from repositories if using Debian / Ubuntu based GNU/Linux distributions. This library is not statically compiled in the binaries.
GLIBCXX version can be checked with a command, outputs all the supported versions, latest is shown at bottom:
Without quotes and guide markings, "strings /usr/lib(press tab here to show all directories starting with letters "lib" and complete by writing right arch directory name)/libstdc++.so.6 | grep GLIBCXX"
If you are having at least GLIBCXX ver. 3.4.20, the wallet runs on first try, otherwise it returns a error.

Go to home folder, create a directory, unpack tarball package and run:
cd ~/
mkdir -p lyrabar
cd lyrabar
tar -xvf lyrabar-0.9.1-(arch).tar
./lyrabar-qt (or daemon lyrabard)

Wallet can be run from graphical side with executing the Lyrabar-qt (with terminal or terminal background) or launched from terminal by issuing a command "./lyrabar-qt" in directory where binaries is extracted in.