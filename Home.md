# Building Apache Zeppelin

The instructions provided below specify the steps to build Apache Zeppelin. on Linux on IBM Z for the following distributions:
* RHEL (7.5, 7.6, 7.7, 8.0)
* Ubuntu (16.04, 18.04, 19.04)

_**General Notes:**_  

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

Apache Zeppelin binaries are available and can be downloaded from [here](http://zeppelin.apache.org/download.html). To use these binaries, Java needs to be installed on mentioned distributions.

### Step 1 : Install Dependencies 
  ```
  export SOURCE_ROOT=/<source_root>/
  ```

#### 1.1) Install Prerequisites

* RHEL (7.5, 7.6, 7.7, 8.0)
  ```
  sudo yum install git tar wget java-1.8.0-openjdk-headless java-1.8.0-openjdk-devel
  ```

* Ubuntu (16.04, 18.04)
  ``` 
  sudo apt-get update
  sudo apt-get install wget tar openjdk-8-jdk 
  ```

#### 1.2) Set Environment Variables
  ```
  export JAVA_HOME=<path to java>
  export PATH=$JAVA_HOME/bin:$PATH
  ```      	

### Step 2 : Start Apache Zeppelin 
Extract binary tar to $SOURCE_ROOT .
* Start Apache Zeppelin 
  ```
  cd $SOURCE_ROOT/<apache_zeppelin_binary_directory>/
  bin/zeppelin-daemon.sh start 
  ```
  Open ```http://localhost:8080/``` in your browser to access Web UI.  

* Check installed Apache zeppelin version

  ```bash
  bin/zeppelin-daemon.sh --version
  ```
  
### References
* https://zeppelin.apache.org/ 
