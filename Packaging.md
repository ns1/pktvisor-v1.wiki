First, make sure version number is correct, then merge develop to master. Then:

```
$ cd pktvisor/
$ make release
$ cd ..
$ cp pktvisor-N.tar.bz2 ~/deb
$ cd ~/deb
$ tar -jxvf pktvisor-N.tar.bz2
$ cd pktvisor-N
$ dpkg-buildpackage -us -uc -b
```
