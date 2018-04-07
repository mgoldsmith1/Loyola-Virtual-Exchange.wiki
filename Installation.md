
## Requirements ## 

* JRE Java SE 8 v1.8.0_121

To install Java 8 you can do so with [Homebrew](https://brew.sh/)

To install Homebrew enter the following at the command line:
```bash
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
Now you can install Java 8 using Homebrew:
```bash
$ brew update
$ brew tap caskroom/cask
$ brew cask install caskroom/versions/java8
```
Check Version:
```bash
$ java -version
java version "1.8.0_121"
Java(TM) SE Runtime Environment (build 1.8.0_121-b13)
Java HotSpot(TM) 64-Bit Server VM (build 25.121-b13, mixed mode)
```

## Installation ##

Cloning Loyola-Virtual-Exchange with Git
```bash
$ git clone https://github.com/mgoldsmith1/Loyola-Virtual-Exchange.git
$ cd Loyola-Virtual-Exchange

```

On OSX, Linux, and Windows from a terminal you can run the application via the following:
```bash
$ ./run.sh
```
To run the client and server individually:

Step 1: Run the server:
```bash 
$ cd osc-project-6/Exchange/jars
$ java -jar server.jar
```
Step 2: In the same directory run the client:
```bash 
$ java -jar client.jar
```
You can also create a script to run the server and client simultaneously using a pipeline:
```bash 
$ cd osc-project-6/Exchange/jars
$ java -jar server.jar | java -jar client.jar
```
From any directory on your local machine, you can also automate the entire sequence of requirements/installation steps by running the install-run.sh file. (Note: If you already have Homebrew and Java 8 the installation will skip this steps, clone, then run the project):
```bash 
$ ./install-run.sh
```