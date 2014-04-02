Install Dependencies by running:

    sudo yum install fuse golang libusb-devel

Then compile go-mtpfs with:

    mkdir /tmp/go
    export GOPATH=/tmp/go
    go get github.com/hanwen/go-mtpfs