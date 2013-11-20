OK, just fooling, there is no page for a fedora install.  I'm hoping there could be something here soon.



There is no golang-go compiler for Fedora.  There is a gcc-go which installs as gccgo.COMPILATION
I'll intersperse my notes with the README instruction

_COMPILATION_

_* Install the Go compiler suite; e.g. on Ubuntu:_
    _sudo apt-get install golang-go_

**There is no golang-go compiler in the Fedora repository.  There is a gcc-go which installs as gccgo.**

_* Install libmtp header files_
    _sudo apt-get install libusb1-devel_

**Not a problem**

_* Then run_

  _mkdir /tmp/go _
  _export GOPATH=/tmp/go_
  _go get github.com/hanwen/go-mtpfs_

**tried: gccgo get github.com/hanwen/go-mtpfs**

**gccgo: error: get: No such file or directory**

**gccgo: error: github.com/hanwen/go-mtpfs: No such file or directory**

**gccgo: fatal error: no input files**

**compilation terminated.**

**So gccgo does not understand the get instruction.**

**Can I use git for that step?**

