# Persistent Bean
[Marksheet](https://github.com/sunilos/SOSSpringBoot/blob/master/src/main/java/com/sunilos/springboot/bean/Marksheet.java) POJO beans is created. It is made persistent class using @Entity annotation. It is mapped with table using @Table annotation 

# DAO (Data Access Object) class 

1. DAO contains data access logic. 
1. DAO is implemented using JPA. 
1. JPA dao is created by extending JpaRepository<persistent-class, primary-key-class> interface. 
1. You do not need to create implementation class of this interface. Spring creates its implementation at run time with basic crud operation methods.

Here we have created [MarksheetRespositoryInt](https://github.com/sunilos/SOSSpringBoot/blob/master/src/main/java/com/sunilos/springboot/dao/MarksheetRespositoryInt.java) dao interface by extends JpaRepository<Marksheet, Long> interface

#Service 
1. Service class contains business logic
1. It handles transactions. 
1. @Transactional annotation is used to make this class transactional
1. It uses DAO to manipulate database 

Here we have created [MarksheetServiceInt](https://github.com/sunilos/SOSSpringBoot/blob/master/src/main/java/com/sunilos/springboot/service/MarksheetServiceInt.java) interface and its implementation class [MarksheetServiceImpl](https://github.com/sunilos/SOSSpringBoot/blob/master/src/main/java/com/sunilos/springboot/service/MarksheetServiceInt.java)

#Form Bean


#REST Controller
 

