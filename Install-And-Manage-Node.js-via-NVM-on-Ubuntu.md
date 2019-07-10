## Step1 - Install NVM
[NVM](https://github.com/nvm-sh/nvm) is Node Version Manager. Use the following command install NVM on your Linux system
```
$ curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash
```
Reload system environment using this command
```
$ source ~/.profile
```
Check the installed version of nvm
```
$ nvm --version
$ 0.34.0
```
## Step 2 - Setup specific version of node.js
### Find available node.js version
```
$ nvm ls-remote
```
You will see a long list of available versions
> ...  
> v10.7.0  
> v10.8.0  
> ...  
### Install your chosen version
```
$ nvm install v10.7.0
$ nvm install v10.8.0
```
### Check the list of current installed version
```
$ nvm list
```
> v10.7.0  
> ->      v10.8.0  
> default -> v10.7.0  
> node -> stable (-> v10.8.0) (default)  
> stable -> 10.8 (-> v10.8.0) (default)  
> iojs -> N/A (default)  
> unstable -> N/A (default)  
> lts/* -> lts/dubnium (-> N/A)  
> lts/argon -> v4.9.1 (-> N/A)  
> lts/boron -> v6.17.1 (-> N/A)  
> lts/carbon -> v8.16.0 (-> N/A)  
> lts/dubnium -> v10.16.0 (-> N/A)

You now see the version `v10.8.0` is set as default version of nodejs.  
Now verify the active version of nodejs:  
```
$ node --version
```
> v10.8.0
### Set default version
Now change the default version to use is `v10.7.0`
```
$ nvm use v10.7.0
```
Check the active version:
```
$ node --version
```
> v10.7.0
## Step 3 - Run application with specific version
```
$ nvm run v10.8.0 app.js
```
## Step 4 - Remove unused version
First need to list out current installed of nodejs version
```
$ nvm list
```
Then remove specific version
```
$ nvm uninstall v10.8.0
```