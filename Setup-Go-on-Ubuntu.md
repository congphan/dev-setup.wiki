## install Go tool  
Download the [archive](https://golang.org/dl/) and extract it into /usr/local, creating a Go tree in /usr/local/go. For example  
```
sudo tar -C /usr/local/ -xzf go1.11.10.linux-amd64.tar.gz
```
here `go1.11.10.linux-amd64.tar.gz` is my downloaded package  
Add `/usr/local/go/bin` to the PATH environment variable. You can do this by adding this line to your `/etc/profile` (for a system-wide installation) or `$HOME/.profile`. In my case I put it in `/etc/profile`:  
```
export PATH=$PATH:/usr/local/go/bin
```
**Note**: changes made to a profile file may not apply until the next time you log into your computer. To apply the changes immediately, just run the shell commands directly or execute them from the profile using a command such as source `$HOME/.profile`  
**Check Go tool installation:** by run from terminal following command:
```
go version
```
You should see the output as: `go version go1.11.10 linux/amd64`
## Setup GOPATH environment
The `GOPATH` environment variable specifies the location of your [workspace](https://golang.org/doc/code.html#Workspaces). Suppose use `$HOME/project` to contain all my source code.
Edit `~/.bash_profile` to add the following line:  
```
export GOPATH=$HOME/project
```
For convenience, add the workspace's bin subdirectory to your PATH:
```
export PATH=$PATH:$GOPATH/bin
```
Save and exit your editor. Then, source your `~/.bash_profile`.
```
source ~/.bash_profile
```
### Test GOPATH installation
Make the directory src/hello inside your workspace (as `project` for my case), and in that directory create a file named hello.go that looks like:
```code
package main

import "fmt"

func main() {
	fmt.Printf("hello, world\n")
}
```
Then build it with the go tool:
```
$ cd $HOME/project/src/hello
$ go build
```
The command above will build an executable named hello in the directory alongside your source code. Execute it to see the greeting:
```
$ ./hello
hello, world
```
## Install [LiteIDE](http://liteide.org/en/doc/install/)
Download the [archive](http://liteide.org/en/download/) and extract it into `/usr/local` or `$HOME`. (The setup is performed in Ubuntu 18.04.1 LTS)
```
 sudo tar -C /usr/local/ -xzf liteidex36.linux64-qt5.5.1.tar.gz
```
and run it:
```
$ cd /usr/local/liteide/bin
$ ./liteide&
```
## Trouble shooting
For some release version it got an error when you run test command `go test`
> runtime/cgo  
> exec: "gcc": executable file not found in $PATH  
It's caused by the CGO_ENABLED is turn on as default. You can check by run  
```
$ go env
```
> CGO_ENABLED="1"
need to turn off by add following command to ~/.profile
```
export CGO_ENABLED=0
```
then run
```
$ source ~/.profile
```