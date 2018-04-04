You can directly use DataSpread via our [cloud-hosted site][siteinfo]. This is the easiest way to explore DataSpread!

To host DataSpread locally, you can either use one of the pre-built war files available [here][warlink], or build the war file yourself from the source.

### Required Software

* [IntelliJ][intelliJ] = Ultimate Version
* [Java Platform (JDK)][java] >= 8
* [PostgreSQL][posrgres] >= 9.5
* [PostgreSQL JDBC driver][jdbc] - 9.4.1208
* [Apache Tomcat][tomcat] >= 8.5.4
* [Apache Maven][maven] >= 3.5.0

### Deploying DataSpread (Developer Mode). 

1. Install PostgreSQL. [Postgres.app][Postgres.app] is a quick way to get PostgreSQL working on Mac computers. For other operating systems, you can check out the guides [here][postgre_install].  

2. Create a database and a user who has access to the database within PostgreSQL.  Record and remember the database name, username, and password. Typically when you have PostgreSQL installed locally, the password is blank.  

3. Install Apache Tomcat. You can use the guide [here][tomcat_install]. Make a note of the directory where tomcat is installed. This directory is known as `TOMCAT_HOME` in all documentation. 

4. Update the Tomcat configuration. You need to update the following file, which is present in the `conf` folder under `TOMCAT_HOME` folder.  

    1. `context.xml` by adding the following text at the end of the file before the closing XML tag.   

	```
	<Resource name="jdbc/ibd" auth="Container"
	          type="javax.sql.DataSource" driverClassName="org.postgresql.Driver"
	          url="jdbc:postgresql://127.0.0.1:5432/<database_name>"
	          username="<username>" password="<password>"
                  maxTotal="20" maxIdle="10" maxWaitMillis="-1" defaultAutoCommit="false" accessToUnderlyingConnectionAllowed="true"/>
	```

	Replace `<database_name>`, `<username>` and `<password>` with your PostgreSQL installation's database name, user name and password respectively.

5. Copy `postgresql-9.4.1208` (Download from [here][jdbc]) to `lib` folder under `TOMCAT_HOME`.  Having this exact version of this file is crucial. 
 
6. Install IntelliJ. You need to make sure you download the ultimate version. You can get the educational account by applying [here][intelliJ account].

7. Check out this repository through IntelliJ using either git or Github. Enable Tool Bars and Tool Buttons in the IntelliJ view. On the right toolbar, click on Maven project and import the dependency. Create a new configuration for local tomcat server. Under deployment section, use the webapp:war exploded as the artifact.

8. Now you are ready to run the DataSpread program. Visit the URL where Tomcat is installed. It will typically be [http://localhost:8080/DataSpread_war/][install_loc] for a local install.


License
----
MIT

[intelliJ]: https://www.jetbrains.com/idea/download/
[intelliJ account]: https://www.jetbrains.com/shop/eform/students
[install_loc]: http://localhost:8080/DataSpread_war/
[tomcat_install]: https://www.ntu.edu.sg/home/ehchua/programming/howto/Tomcat_HowTo.html
[postgre_install]: https://wiki.postgresql.org/wiki/Detailed_installation_guides
[Postgres.app]: http://postgresapp.com
[jdbc]: https://jdbc.postgresql.org/download/postgresql-9.4.1208.jar
[ant]: https://ant.apache.org/bindownload.cgi
[tomcat]: http://tomcat.apache.org/download-80.cgi
[java]: http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html
[posrgres]:https://www.postgresql.org/download/
[siteinfo]: http://kite.cs.illinois.edu:8080
[zksite]: https://www.zkoss.org/product/zkspreadsheet
[postgressite]: https://www.postgresql.org/
[warlink]: https://github.com/dataspread/releases/releases
[dataspread-github]: http://dataspread.github.io
[dataspread-site]: http://data-people.cs.illinois.edu/dataspread.pdf
[maven]: https://maven.apache.org/install.html
