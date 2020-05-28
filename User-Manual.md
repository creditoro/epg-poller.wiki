EPG Poller is an ETL (extract, transform and load) application for Creditoro.
It's extracting channel - and production data from [tvtid.tv2.dk](https://tvtid.tv2.dk) and transforms said data to requests that the [Creditoro API](https://api.creditoro.nymann.dev) can understand.

### User Manual
If Docker Compose is not installed on your system, please [install it](https://docs.docker.com/compose/install/).  

Now you can write the following command and the EPG-Poller will run automatically once ever 24 hours.

`docker-compose up`


### How do I compile?
In order to compile the program you need to have [Maven](https://maven.apache.org/install.html) installed and Java JDK version 13 (either [Oracle's JDK 13](https://www.oracle.com/technetwork/java/javase/downloads/jdk13-downloads-5672538.html) or [OpenJDK 13](https://openjdk.java.net/projects/jdk/13/))

`mvn package --file pom.xml`

### How do I run the program?
`java -jar /path/to/program.jar`