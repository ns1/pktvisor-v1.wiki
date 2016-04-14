
```
$ cd pktvisor/
$ git checkout develop
$ vim Makefile [make sure version is right]
$ vim debian/changelog [add entry]
$ git checkout master
$ git merge develop
$ make release
$ git push --tags
$ cd ..
$ cp pktvisor-N.tar.bz2 ~/deb
$ cd ~/deb
---
$ tar -jxvf pktvisor-N.tar.bz2
$ cd pktvisor-N
$ dpkg-buildpackage -us -uc -b
---
$ cd ~/workspace/pktvisor
$ git checkout develop
```
