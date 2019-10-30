To set up SeMi in a new Linux (Ubuntu 18.04) machine you have to ensure that the following components are correctly installed.

The first step is to update the system:

```bash
$ sudo apt update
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

