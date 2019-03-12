# About SOSSpringBoot Repository
This contains SpringBoot application example. It contains REST controller that communicates with MySQL with help of JPA.

# Technologies Used
1. Spring Boot
1. JPA
1. Hikari DataSource 
1. MySQL
1. Maven
1. Eclipse Neon
1. Tomcat default port 8080

# Configuration files
1. [com.sunilos.springboot.SOSApp.java](https://github.com/sunilos/SOSSpringBoot/blob/master/src/main/java/com/sunilos/springboot/SOSApp.java)
It starts the application.
1. [application.properties](https://github.com/sunilos/SOSSpringBoot/blob/master/src/main/resources/application.properties)
It contains database driver and hibernate parameters.

# Test program
Use [Postman](https://learning.getpostman.com/docs/postman/launching_postman/installation_and_updates/) to test following REST APIs:
1. http://localhost:8080/Marksheet : displays health of bean an says fit and fine
1. http://localhost:8080/Marksheet/get/1 : returns marksheet of ID 1
1. http://localhost:8080/Marksheet/search : returns list of marksheets
1. http://localhost:8080/Marksheet/rollno/A1 : returns Marksheet of given A1 roll number
1. http://localhost:8080/Marksheet/meritlist : returns merit list of students
1. http://localhost:8080/Marksheet/delete/1 : deletes marksheet of given id
1. http://localhost:8080/Marksheet/save : adds or updates a markhseet

[Click here to download Postman](https://www.getpostman.com/downloads/) 

# Annotations Used
1. @RestController Defines a controller
1. @Service Defines a service bean
1. @Repository Defines a DAO bean

# Configure and Run Project
See #Import and Run project in Eclipse
Read http://www.sunilos.com/Home/java-development-environment-setup/import-an-eclipse-project#TOC-Import-Eclipse-Project-from-GitHub

