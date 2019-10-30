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

## NodeJS

```bash
$ curl -sL https://deb.nodesource.com/setup_8.x -o nodesource_setup.sh
$ ./nodesource_setup.sh
$ sudo apt-get install nodejs
```

* Nodejs tested version: 12.13.0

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