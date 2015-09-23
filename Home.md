Welcome to the ChitSheet wiki!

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





