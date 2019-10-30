In this section we explain how to install SeMi and its external libraries.

## Node.js component

To install the Node.js component, you can run the following script from the root folder:

```bash
$ npm install
```

## Python component

To install the Python component, you can run the following script to create and activate a conda virtual environment and install pip:

```bash
$ conda create -n semi python=3.6
$ conda activate semi
```

To install all necessary packages, you can run:

```bash
$ pip install -r requirements.txt
```

## JARQL Component
In order to use JARQL you need to create the JARQL jar file with the following command and move it in the root directory:

```bash
$ cd libs/jarql/
$ mvn package -Pexecutable
$ mv target/jarql-1.0.1-SNAPSHOT.jar ../../jarql-1.0.1-SNAPSHOT.jar
```

## RODI component
To build the RODI benchmark and create a working .jar you can launch the following script:


```bash
$ cd libs/rodi
$ ./create_jar.sh
```