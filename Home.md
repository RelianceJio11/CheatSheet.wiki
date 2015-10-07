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





************NEVER DELETE ANYTHING, USE UNINSTALLER ONLY***************************
constructors
try catch finally
constructor overloading
function overloading
interfaces
abstract classes
Normalisation in data
what is enterprise architecture?

SOAP
REST
JSON
multicasting vs broadcasting
Notes:
1) factories.conf - for servers configuation
)  C:\oraclexe\app\oracle\product\11.2.0\server\jdbc\lib needs to be copied in TRA lib for JDBC connection
3) read file vs parse data : read file reads entire file whereas parse data takes data or records in small chunk
9/9/2015
global variables
shared variables
job shared variable
process variables
ack modes of QUeue
11/09/2015
framework developed for handling errors in RJIL use CLE(COMMON HANDLING AND ERROR HANDLING)
SLA: Service level Agreement
check points to maintain the stAte of process & avoid duplication
CDM: Canonical Data Mode
max jobs, flow limit , acivation limit  ???

21/09/2015

plug in vs Adapter
publish by value vs publish by reference
jdbc adpter vs ADB adapter
encountered an error : Got SDK error in method <main()>: 
	  Error code: AESDKJ-0407
	  Error Message: "Rv error: "Native implementation required
	Solution: copied libeay32.dll & ssleay32.dll from “C:\tibco\tibrv\8.3\bin” to “C:\Windows\System32”
To start adapter: 
hi for all adapters there to start successfully when all the configuratios are correct and in the ems server the dynamic creation of topic is turned off then the adapter can't start successfully because it expects a temparary queue to receive the successfully stop notification. in ur topics create a topic called ">" then try to start if it started then it is the problem of that topic permissions which is not allowing ot create the dynamic topic.... then u need to plan to create it manually or how ever u want....

source control
GIT
GITHUB
BITBUCKET
GITHUB DESKTOP
SOURCE TREE
SVN
JENKINS
************NEVER DELETE ANYTHING, USE UNINSTALLER ONLY***************************






30/09/2015
“SAP R3 ADAPTER”

CRM: CUSTOMER RELATIONSHIP MANAGEMENT
Types of communications: Synch, Asynch
Modes:
1.	RFC: Remote function call
2.	IDoc: Intermediate Documents
SAP CRM:
While using ADAPTER open ur designer in administrator mode

STEPS:
Right click  -  adapter- R3 adapter –R3 adpter Config
Config-
SIT- SYSTEM INTEGRATION TESTING
ST- SYSTEM TESTING
E2E- END TO END TESTING
REPROD- REPRODUCTION
REPLICA- COPY OF PRODUCTION ENVIRONMENT
PRODUCTION
DEV- DEVELOPMENT
MIG – MIGRATION FROM 1 EV TO 2 EV

INBOUND –SENDING RQT , FIRE N FORGET
OUTBOUND- GETTING THE REQ
TERMINATION TOPIC- TO STOP THE CONNECTION 
HOW TO CONFIGURE IN LOAD BALANCE MODE???
OPEN R3 COCONNECTION /CLIENT CONECTIONS-SELECT LOAD BALANCING MODE


TO CREATE SAP ADAPTER IN LB 
R3 CON  CLIENT CONNECTION  SELECT LB MODE – CLIENT CONECTION TYPE AS LB MODE   APPLY   Give GVs ADAPTER SERVICES FOLDER  CLICK ON RFC   GO TO ADVANCE TAB  client conn reference SELECT THE LATEST CREATED LB CLIENT CONNECTION

FOR UNDRLINED JMS TRASPORT IN ADAPTER SERVICES FOLDER ADVANCED SESSIONFILLED IN REQD VALUES FOR R3 TOPIC SESSION AND QUEUE SESSION

QUEUE NAME : “RIL4G.COMPONENT.RFC NAME”

HOW TO START THE ADAPTER IN DESIGNER: 
TOOLS  SHOW ADAPTER TESTER 




Session 2: 
TIBCO BE (BUSINESS EVENTS) / OE (ORCHESTATION ENGINE) – FLOW CONTROL
TIBCO MDM/EDIF(ENTERPRISE DTA INFRA-STRUCTURE FRAMEWORK)  DATA MANAGEMENT 
TIBCO BPM
## TIBCO CLE (COMMON LOGGING & EXCEPTION HANDLING): FOR MAINTAINING LOGS 
O2A : ORDER TO ACTIVATION
MACD: MOVE ADD CHANDGE DELETE
U2C: USAGE TO CHARGE

O2A:
EXTERNAL SYSTEMS : 1. NE (NOTIFICATN ENGINE) TO CUSTOM, AGENT, DEALER(CHROMA)
2.	CNUM: CUSTOMER NO MNGMT SYSTEM : TRAI( NO RESV N DESCRIPTN)
3.	IDAM: IDENTITY AND ACCESS MANAGEMENT SYSTEM  USER DATA & SERVICE MAINTAIN
4.	OC/OM : ORDER CHANGE/MANAGEMENT HANDLES THE NETWORK LAYER
5.	SAP 
CRM  DB
 PRM (PROD)/ JIO CCARE HANDLES WORK ORDER WHICH HANDLES FTTX –FIBER TO THE X (HOME), INSTALLATION OF FIBER IS HANDLED BY WORK ORDER
CC (CONVERGENT CHARGING) BILLING 
 CI (CONV INVOICING) INVOICE
HANA CACHE (SCALABILITY)
6.	ESTEL: 
	VOUCHER MGMT 
                                         DECIDES PLANS AND CHARGES FOR CC

O2A:
CST/AGENTCHANNEL TO PLACE ORDER (MPOS/TPOS/RPOS)  BW (CST ORD MGMT)  INTERFACE USED HERE IS SUBMIT CST ORDER SAP ADAPTER SAP CRM ( ISUES TWO IDOC FOR SUCCESSFUL N FAILURE) IF ORDER IS SUCCESSFULLY PLACED CRM WILL ISSUE CUST ORDER  &  ISSSUE CUSTOMER PROFILE

KCU- KEY CUSTOMER UPDATE
SON- SERVICE ORDER NOTIFIC  ACK TO OC
FULLFILL STATUS UPDATE----------------


PRODUCT-----------------------
1.	PROVISIONING   STATUS UPDATE (ANOTHER KCU ) ID ML020
2.	UPDATE PROVISIONAL MILESTONE(KCU) 
3.	FULLFILEED STATUS UPDATE (KCU ML098)
4.	ACTIVATE PLAN
OE--BW COMP (CHARGING ACCOUNT MANAGEMENT)--SAP CC
5.	ADD SERVICE ENTITTY
6.	PRODUCT COMPLETE

OFFER LEVEL----------------------------------------------------------------------------------------------------
1.	ACTIVATION NOTIFI
2.	SERVICE ORD ACT NOTIF



<Item type="pack">
    <Name>general data pack</Name>
    </Item> 
  
   <Item type="pack">
    <Name>night data pack</Name>
    </Item>






<Item type="pack">
    <Name>local call </Name>
    </Item> 
  
   <Item type="pack">
    <Name> std call </Name>
</Item>






05/10/2015
MACD
CUG CLOSED USER GROUP
FF FRIENDS AND FAMILY
MACD  1. PLAN CHANGE 2. CUG/FF 3. OTHER
PLAN CHANGE - ADD ADON
DELETE ADDON
BILL PLAN CHANGE
CUG/FF 
                    CREATE CUG
          		DELETE CUG 
		JOIN CUG
		UPDATE CUG

                    CREATE FF
          		DELETE FF 
		JOIN FF

OTHER SUSPEND
RESUME
OGBAR
SAFE CUSTODY
ADD DEVICE
SIM CHANGE 
MSISDN CHANGE
DND/ UPDATE
