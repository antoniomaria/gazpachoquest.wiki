# Install Git, if needed
To perform the next step you must have Git installed. (Check that you have a _git_ command before proceeding.)
If you do not have a working Git installation, follow the instructions on the [Git downloads page](http://git-scm.com/downloads). 

# Fetch the repository
`
git clone https://github.com/antoniomaria/gazpachoquest.git
cd gazpachoquest
`

# Install Java JDK and Apache Maven, if needed
* [Java JDK 8.](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) or higher.
* [Apache Maven 3.3.3](https://maven.apache.org/download.cgi) or higher.

Ensure JAVA_HOME environment variable is set and points to your JDK installation and M2_HOME environment variable is set and points to your Maven installation.

# Build the application #

`
mvn -pl tomee-assembly -am install
`

After this step gazpachoquest-rest-web.war will be generated under directory:

`
$HOME/git/gazpachoquest/rest/rest-web/target
`
