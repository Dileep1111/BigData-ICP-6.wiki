Welcome to the BigData-ICP-6 wiki!
NAME : DILEEP KUMAR DURGAM
Student-ID : 16261222
Class-ID : 3


Sqoop is a tool designed to transfer a data between Hadoop and relational data base servers.

Use cases:
1) part 1.
2) part 2.
3) part 3.

**part 1:**
Using Sqoop to import and export mySQL Tables to HDFS.
first, we will import sql table to Hadoop file system, to do this we should have a table in sql.
so I am creating a sql table(creating a database , use the same database to create a table) with certain data.




![creating table and inserting](https://raw.githubusercontent.com/Dileep1111/BigData-ICP-6/master/Source/ScreenShots/Part1/sql%20table%20part%202.png)




![showing a table in sql](https://raw.githubusercontent.com/Dileep1111/BigData-ICP-6/master/Source/ScreenShots/Part1/sql%20table%20part1.png)





After creating a sql table we have to export it to the hdfs file system.
 In the following figure fig1 we have find a command to from mysql to to Hadoop through sqoop.


![fig 2](https://raw.githubusercontent.com/Dileep1111/BigData-ICP-6/master/Source/ScreenShots/Part1/hadoop%20import%20i.png)

In the following figure fig2 we can see that mysql table imported to Hadoop file system. In the last two lines we can see that "ImportJobBase: Transferred 42 bytes and retrieved 3 records."


![fig 2](https://raw.githubusercontent.com/Dileep1111/BigData-ICP-6/master/Source/ScreenShots/Part1/hadoop%20import%20ii.png)

In the following figure fig3 shows table in Hadoop file system.


![fig 3](https://raw.githubusercontent.com/Dileep1111/BigData-ICP-6/master/Source/ScreenShots/Part1/hadoop%20iii.png)

Next, we export a file(table) from HDFS to mysql through sqoop.

Here we created a  another table in mysql and imported to HDFS and  then deleted table from mysql , finally we will export the same table from HDFS to mysql.

we will explore more in following screenshots.
 In this figure, mysql-table employee1 is created and inserted data which we import to HDFS.

![fig 4](https://raw.githubusercontent.com/Dileep1111/BigData-ICP-6/master/Source/ScreenShots/Part1/export%20sql%20i.png)



In the following figure we will import mysql-table employee1 from mysql to HDFS.

![fig 5](https://raw.githubusercontent.com/Dileep1111/BigData-ICP-6/master/Source/ScreenShots/Part1/exporthadoop%20iii.png)


![fig 6](https://raw.githubusercontent.com/Dileep1111/BigData-ICP-6/master/Source/ScreenShots/Part1/export%20hadoop%20iv.png)


The following figure shows the table in HDFS File system.


![fig 7](https://raw.githubusercontent.com/Dileep1111/BigData-ICP-6/master/Source/ScreenShots/Part1/export%20hadoop%20v.png)


![fig 8](https://raw.githubusercontent.com/Dileep1111/BigData-ICP-6/master/Source/ScreenShots/Part1/export%20hadoop%20vi.png)


Following table shows empty mysql-table employee in which we are going to export our data.It is mandatory to create a  empty table with same columns.

![fig 9](https://raw.githubusercontent.com/Dileep1111/BigData-ICP-6/master/Source/ScreenShots/Part1/1.png)


In the following table we export from Hadoop to mysql table named employee;
we have commands in figure.

![fig 10](https://raw.githubusercontent.com/Dileep1111/BigData-ICP-6/master/Source/ScreenShots/Part1/exporthaddop12.png)


![fig 11](https://raw.githubusercontent.com/Dileep1111/BigData-ICP-6/master/Source/ScreenShots/Part1/hadoopexport13.png)



The following figure represents the exported table in mysql.


![fig 12](https://raw.githubusercontent.com/Dileep1111/BigData-ICP-6/master/Source/ScreenShots/Part1/2.png)

By this we completed import and export from Hadoop file system to mysql.


**PART 2 : **

In this part we import and export data , to and from, Hive and HDFS.

Data we use in Hive is : 

![fig 1](https://raw.githubusercontent.com/Dileep1111/BigData-ICP-6/master/Source/ScreenShots/Part%202/data%201.png) 

we explore further in following screen shots.

In the following figure,
first created database db1 then used to create a table emp1 in hive, then data is loaded into hive from local file system.

![fig 2](https://raw.githubusercontent.com/Dileep1111/BigData-ICP-6/master/Source/ScreenShots/Part%202/hive1.png)

Hive tables are stored in HDFS File system , So it is easy to import data from HDFS to mysql.
The folder at which it stores in HDFS and data in table is shown in the following figure.


![fig 3](https://raw.githubusercontent.com/Dileep1111/BigData-ICP-6/master/Source/ScreenShots/Part%202/hive%202.png) 


following figure represents the import command to import data from HDFS to mysql.

![fig 4](https://raw.githubusercontent.com/Dileep1111/BigData-ICP-6/master/Source/ScreenShots/Part%202/hive%203.png)

![fig 5](https://raw.githubusercontent.com/Dileep1111/BigData-ICP-6/master/Source/ScreenShots/Part%202/hive%204.png)


The following figure shows the output in mysql,data in table.

https://raw.githubusercontent.com/Dileep1111/BigData-ICP-6/master/Source/ScreenShots/Part%202/sql%20part2%201.png


Here now we completed sqoop import and export commands used to transfer data from Hive to mysql.


PART 3.

In the following figure Shows table in hive and the data we choose is stocks.



![HIVE TABLE](https://raw.githubusercontent.com/Dileep1111/BigData-ICP-6/master/Source/ScreenShots/Part%203/Hive%20Table.png)



The following figure represents Statistics query.


![Statistics](https://raw.githubusercontent.com/Dileep1111/BigData-ICP-6/master/Source/ScreenShots/Part%203/Statistics.png)



The following figure represents Identification query.




![Identification](https://raw.githubusercontent.com/Dileep1111/BigData-ICP-6/master/Source/ScreenShots/Part%203/Identification.png)


The following figure represents WordCount query.

![wordciunt_query](https://github.com/Dileep1111/BigData-ICP-6/blob/master/Source/ScreenShots/Part%203/WordCountQuery%20fig1.png)




BONUS : 



![BONUS](figure 4)


