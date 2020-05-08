You as a developer/contributor can choose between two environments to run this project, as follows:

**Local (a.k.a. DEV environment)**

Before running the proper commands, ensure that both Kafka and MySQL are **locally** installed and running.
After setting them up, simply run the following commands on a terminal window:

`cd <path-to-project-root>/findagig/findagig-batch`

`mvn spring-boot:run -Dspring-boot.run.profiles=local`


**PRODUCTION**

Simply issue the following commands on a terminal window, as no additional installation is necessary:

`cd <path-to-project-root>/findagig/findagig-batch`

`mvn spring-boot:run -Dspring-boot.run.profiles=prod`