Configuring R/rJava/RJDBC on Mac OS X
=====================================

This how-to will walk you through how to setup your R environment such that it can connect to Snowflake via JDBC. This walkthrough assumes you have none of the required software installed on Mac OS X.

Note: newer versions of the software packages referenced may exist, so feel free to use the latest version.

## Overview

This is the list of software downloads needed in order to connect R via `RJDBC` to Snowflake:

* Xcode Command Line Tools
* Java 6
* Java 8
* R
* rJava source package
* Snowflake JDBC jar file
* RStudio (optional)

If you have any of this software already installed, you can skip that section.

## Open Terminal.app

We'll change to the Downloads directory as we'll have to download some packages from the internet.

```
cd $HOME/Downloads
```

Just to make debugging easier if something does not go as planned, log all output.

```
script osx-rjava-install.log
```

### Xcode Command Line Tools
We need Xcode Command Line Tools, by running this command we will invoke the downloader if not installed, otherwise it will report it is already installed.

```
xcode-select --install
```

### Java 6
Install the legacy Java 6 runtime which is needed despite us not going to use Java 6.

```
curl -#ROL https://support.apple.com/downloads/DL1572/en_US/javaforosx.dmg
open javaforosx.dmg
```

Now walk through the install to complete.

### Java  8
Install Java 8. Note: newer versions may be available.

```
curl -#ROL -b "oraclelicense=a"  http://download.oracle.com/otn-pub/java/jdk/8u60-b27/jdk-8u60-macosx-x64.dmg
open jdk-8u60-macosx-x64.dmg
```

Now walk through the install to complete.

We'll run these two commands to output Java installations and what the current command defaults to.  They are informative only.

```
/usr/libexec/java_home -V
java -version
```

You should see something like

```
bash-3.2$ /usr/libexec/java_home -V
Matching Java Virtual Machines (3):
    1.8.0_60, x86_64:	"Java SE 8"	/Library/Java/JavaVirtualMachines/jdk1.8.0_60.jdk/Contents/Home
    1.6.0_65-b14-468, x86_64:	"Java SE 6"	/Library/Java/JavaVirtualMachines/1.6.0.jdk/Contents/Home
    1.6.0_65-b14-468, i386:	"Java SE 6"	/Library/Java/JavaVirtualMachines/1.6.0.jdk/Contents/Home

/Library/Java/JavaVirtualMachines/jdk1.8.0_60.jdk/Contents/Home

bash-3.2$ java -version
java version "1.8.0_60"
Java(TM) SE Runtime Environment (build 1.8.0_60-b27)
Java HotSpot(TM) 64-Bit Server VM (build 25.60-b23, mixed mode)
```

### R for OS X
Download and install the R package for OS X.

```
curl -#ROL https://cran.rstudio.com/bin/macosx/R-3.2.3.pkg
open R-3.2.3.pkg
```

Now walk through the install to complete.

Now we need to tell R to use our Java 8 as it's `JAVA_HOME`

```
R CMD javareconf
```

You should see output similar to

```
Java interpreter : /usr/bin/java
Java version     : 1.8.0_60
Java home path   : /Library/Java/JavaVirtualMachines/jdk1.8.0_60.jdk/Contents/Home/jre
Java compiler    : /usr/bin/javac
Java headers gen.: /usr/bin/javah
Java archive tool: /usr/bin/jar
Non-system Java on OS X

trying to compile and link a JNI program
detected JNI cpp flags    : -I$(JAVA_HOME)/../include -I$(JAVA_HOME)/../include/darwin
detected JNI linker flags : -L$(JAVA_HOME)/lib/server -ljvm
clang -I/Library/Frameworks/R.framework/Resources/include -DNDEBUG -I/Library/Java/JavaVirtualMachines/jdk1.8.0_60.jdk/Contents/Home/jre/../include -I/Library/Java/JavaVirtualMachines/jdk1.8.0_60.jdk/Contents/Home/jre/../include/darwin -I/usr/local/include -I/usr/local/include/freetype2 -I/opt/X11/include    -fPIC  -Wall -mtune=core2 -g -O2  -c conftest.c -o conftest.o
clang -dynamiclib -Wl,-headerpad_max_install_names -undefined dynamic_lookup -single_module -multiply_defined suppress -L/Library/Frameworks/R.framework/Resources/lib -L/usr/local/lib -o conftest.so conftest.o -L/Library/Java/JavaVirtualMachines/jdk1.8.0_60.jdk/Contents/Home/jre/lib/server -ljvm -F/Library/Frameworks/R.framework/.. -framework R -Wl,-framework -Wl,CoreFoundation


JAVA_HOME        : /Library/Java/JavaVirtualMachines/jdk1.8.0_60.jdk/Contents/Home/jre
Java library path: $(JAVA_HOME)/lib/server
JNI cpp flags    : -I$(JAVA_HOME)/../include -I$(JAVA_HOME)/../include/darwin
JNI linker flags : -L$(JAVA_HOME)/lib/server -ljvm
Updating Java configuration in /Library/Frameworks/R.framework/Resources
Done.
```

Now install `rJava` from source and compile it against the Java 8 JDK.

```
R --quiet -e 'install.packages("rJava", type="source", repos="http://cran.us.r-project.org")'
```

Note: On OS X 10.11 (El Capitan) this may fail with the following error:

```
checking whether JNI programs can be compiled... yes
checking JNI data types... configure: error: One or more JNI types differ from the corresponding native type. You may need to use non-standard compiler flags or a different compiler in order to fix this.
ERROR: configuration failed for package ‘rJava’
```
If you see this error use the following:

```
curl -#ROL https://www.rforge.net/rJava/snapshot/rJava_0.9-8.tar.gz
R CMD INSTALL rJava_0.9-8.tar.gz
```

Now let's check that rJava can be loaded correctly and returns the correct JDK version.
This command should return the string `1.8.0_60-b27` (or whatever Java 8 version you installed).

```
R --quiet -e 'library("rJava"); .jinit(); .jcall("java/lang/System", "S", "getProperty", "java.runtime.version")'
```

### Finish
Exit from the script logging.

```
exit
```

## Getting the Snowflake JDBC jar file

Login to your Snowflake account via the web portal and download the JDBC jar from the Help page.  
Save this file to your Downloads folder ($HOME/Downloads)

## Test out JDBC connectivity to Snowflake

You can use the follow R code to do a quick smoke test for connectivity

```
# Things you need to change:
# - classPath (change "admin" to your login name)
# - account name in the JDBC URL (change "acme" to your account name)
# - username (your username)
# - password (your password)

if (!require("RJDBC")) {
  install.packages("RJDBC",repos="http://cran.rstudio.com/")
  library("RJDBC")
}

jdbcDriver <- JDBC(driverClass="com.snowflake.client.jdbc.SnowflakeDriver",
                   classPath="/Users/admin/Downloads/snowflake_jdbc.jar")
jdbcConnection <- dbConnect(jdbcDriver,
                  "jdbc:snowflake://acme.snowflakecomputing.com:443/?account=acme",
                  "username",
                  "password")
result <- dbGetQuery(jdbcConnection, "select current_timestamp() as now, current_user() as user")
print(result)
dbDisconnect(jdbcConnection)

```

## Using RStudio.app or R.app

In order to use `rJava` with [RStudio](http://www.rstudio.com/) or R console (R.app) you will need to launch it from the command line in Terminal.app like such:

```
LD_LIBRARY_PATH=`/usr/libexec/java_home`/jre/lib/server open -a rstudio
```
```
LD_LIBRARY_PATH=`/usr/libexec/java_home`/jre/lib/server open -a R
```

This is a known limitation with RStudio on OS X. See this link for more details:
[https://support.rstudio.com/hc/communities/public/questions/200650933-rJava-fails-to-load-in-RStudio-Desktop-OS-X]
(https://support.rstudio.com/hc/communities/public/questions/200650933-rJava-fails-to-load-in-RStudio-Desktop-OS-X)

## Alternate solution to loading RStudio

Based on this [Stack Overflow thread](http://stackoverflow.com/questions/30738974/rjava-load-error-in-rstudio-r-after-upgrading-to-osx-yosemite), one can use the following to work around the `libjvm.dylib` loading issues.

```
sudo ln -s $(/usr/libexec/java_home)/jre/lib/server/libjvm.dylib /usr/local/lib
```
