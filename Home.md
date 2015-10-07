**Welcome to the CheatSheet wiki!**


For JDBC Connection:
Copy a File called ojdbc6.jar from C/oracle.exe/app/oracle/product/11.2/server/jdbc/lib
and paste it to C/tibco/bw/5.9/bin  and to C/tibco/tra/5.7/lib.

For JMS Connection:
Whil connecting with server,if we found error like name not found then
Copy Factories.CONF file from C/tibco/ems/6.3/samples  and paste it to C/tibco/EMS/6.3

For HTTP Connection:
The Port number should be Above 9000 for Proper Connection.

 **Error1 :RV Error-native implementation required**

 Solution: 
 It is version problem of Tibco check versions of your installable.
 Initially TRA 32 bit was installed and error was solved by installing Tibco TRA 64 bit version

**Note1**

Do not manually delete any folder or file from the product folder in C: 


**Error2 : Error in Engine command while using checkpoint for recovery**

Solution:
Enter the following in the Test Engine User args field of the Advanced Test Settings dialog while testing. 
-bw.engine.enableJobRecovery true -bw.engine.autoCheckpointRestart false

**Error3: Null pointer Exception** 

Solution: Check whether data you are trying to update or insert are pointing to proper location.It can also be because of Bad Mapping.


**Note2**
While using Group Activity,It is necessary that you specify index to the Input parameters.

**Note3**
While Updating or writing a Query if in sql statment you have written a parameter which equals to ? then in prepared parameters it must be defined in same sequence as it is written above.

**Error4: Connection refused or Connection timed out error while using HTTP Request and Response.**

Solution: While Running Run both the processes containing HTTP send Request and HTTP Receiver Simultaneously.

**Error5: JDBC Error Reported The network adapter could not establish the connection.**

Solution: Check your JDBC Conection.

**Error6: The Document is not a well formed Document.**

Solution: You are Mapped Wrong Check the Input Mapping.

**Error7: Process Initialization Failed error**

Solution: At Input Mapping you are trying to Map Repeating Element With the Non repeating one. check that and give value or Index variable(if using Group) at filter option.

**Error8: Binding Error Occurs input/output Data Invalid**

Solution: Check Input Mapping Datatype of the elements should be same while Mapping. 

**Error9: Input data Invalid. Specific element is NAN(Not a No.)**

Solution: Wrong Mapping in the XPath Formula Builder check that one. 

**Error 10: Premature End of file in Parse XML
Solution: Read file output is not mapped to Parse XML In Input tab

**Error 11: Not going inside the group while running the process
Solution: truncate all tables related to group activity

**Error 12: java.lang.OutofMemoryException
Solution: More than 1 more process are tested together





