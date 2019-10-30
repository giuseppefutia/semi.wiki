To set up SeMi in a new Linux (Ubuntu 18.04) machine you have to ensure that the following components are correctly installed.

The first step is to update the system:

```bash
$ sudo apt update
$ sudo apt-get install build-essential
```

## Git

```bash
$ sudo apt install git
$ git --version
```

Considering the dimension of the submodule repositories, you need to run the following command:

```bash
$ git config --global http.postBuffer 524288000
```

* Git tested version: 2.11.0

## Python

The Python component should be installed using [Anaconda](https://www.anaconda.com/distribution/):

```bash
$ curl -O https://repo.anaconda.com/archive/Anaconda3-2019.03-Linux-x86_64.sh
$ sha256sum Anaconda3-2019.03-Linux-x86_64.sh
$ ./Anaconda3-2019.03-Linux-x86_64.sh
```

* Anaconda tested version: 2019.03-Linux-x86_64

## Nvm and Node.js

```bash
$ curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.8/install.sh | bash
$ source ~/.nvm/nvm.sh
$ nvm install 11.15.0
$ npm audit fix
```

* Node.js tested version: 11.15.0

## Java

```bash
$ sudo apt install default-jdk
```

* Tested version of Java: OpenJDK 1.8.0_232

In your Java environment, you also need to install [Maven](https://maven.apache.org/) as follows:

```bash
$ sudo apt install maven
```

* Tested version of Maven: 3.3.9