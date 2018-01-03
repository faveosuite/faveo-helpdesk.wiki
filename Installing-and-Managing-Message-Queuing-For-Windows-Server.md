**# Message Queuing (MSMQ)**

Microsoft Message Queuing or MSMQ is a message queue implementation developed by Microsoft and deployed in its Windows Server operating systems since Windows NT 4 and Windows 95. Windows Server 2016 and Windows 10 also includes this component. In addition to its mainstream server platform support, MSMQ has been incorporated into Microsoft Embedded platforms since 1999 and the release of Windows CE 3.0

MSMQ is essentially a messaging protocol that allows applications running on separate servers/processes to communicate in a failsafe manner. A queue is a temporary storage location from which messages can be sent and received reliably, as and when conditions permit. This enables communication across networks and between computers, running Windows, which may not always be connected. By contrast, sockets and other network protocols assume that direct connections always exist.

MSMQ is responsible for reliably delivering messages between applications inside and outside the enterprise. MSMQ ensures reliable delivery by placing messages that fail to reach their intended destination in a queue and then resending them once the destination is reachable. It also supports security and priority based messaging. Dead letter queues can be created for looking at messages which timed out or failed for other reasons.

MSMQ supports both durable and non-durable messaging to make a trade of between performance or consistency by writing messages to disk or only in RAM. Non-durable messaging can only be achieved by sending express messages via non-transactional queues.

MSMQ also supports transactions. It permits multiple operations on multiple queues, with all of the operations wrapped in a single transaction, thus ensuring that either all or none of the operations will take effect. Microsoft Distributed Transaction Coordinator (MSDTC) supports transactional access to MSMQ and other resources to achieve transactional exact once processing.

The following ports are used for Microsoft Message Queuing operations:

TCP: 1801
RPC: 135, 2101*, 2103*, 2105*
UDP: 3527, 1801
* These port numbers may be incremented by 11 if the initial choice of RPC port is being used when Message Queuing initializes. Port 135 is queried to discover the 2xxx ports.

**# Install Message Queuing**

Applies To: Windows 7, Windows 8, Windows Server 2008 R2, Windows Server 2012

Use this procedure to install a Message Queuing server on a computer running Windows® 7 or Windows Server® 2008 R2. A Message Queuing server can perform the following actions:

* Run the Message Queuing service

* Host queues

* Send and receive messages

* Operate while disconnected from the network

* Membership in the local Administrators group, or equivalent, is the minimum required to complete this procedure.

**## Installing Message Queuing on Windows 7**

To install Message Queuing on Windows 7

* Open Control Panel.

* Click Programs , and then under Programs and Features , click Turn Windows features on or off .

-or-

* Click Classic View , double-click Programs and Features , and then in the tasks pane, click Turn Windows features on or off .

* Expand Microsoft Message Queue (MSMQ) Server , expand Microsoft Message Queue (MSMQ) Server Core , and then select the check boxes for the Message Queuing features that you want to install.

* Click OK .

* If you are prompted to restart the computer, click OK to complete the installation.

**## Installing Message Queuing on Windows Server 2008 R2**

To install Message Queuing on Windows Server 2008 R2

* Click Start , point to Programs , point to Administrative Tools , and then click Server Manager to display the Server Manager.

* Click Add Features to start the Add Features Wizard .

* Expand MSMQ , expand MSMQ Services , and then select the check boxes for the Message Queuing features that you want to install.

* Click Next , and then click Install .

* If you are prompted to restart the computer, click OK to complete the installation.

**### Setting Permissions in Active Directory Domain Services Before Installing the Routing Service or the Directory Service Integration Features of Message Queuing**

The successful installation of the Routing Service feature on a Windows Server 2008 R2 computer that is not a domain controller, or the Directory Service Integration feature of Message Queuing on a Windows Server 2008 R2 computer that is a domain controller requires that specific permissions are set in Active Directory Domain Services. Follow these steps to grant the appropriate permissions in Active Directory Domain Services before installing these features.

To grant permissions for a computer object to the Servers object in Active Directory Domain Services before installing the Routing Service feature on a computer that is not a domain controller
Click Start , point to Programs , point to Administrative Tools , and then click Active Directory Sites and Services to open Active Directory Sites and Services .

* Click to expand Active Directory Sites and Services , click to expand Sites , and then click to expand the site which this computer will be a member of.

* Right-click Servers and select Properties to display the Servers Properties dialog box.

* Click the Security tab of the Servers Properties dialog box.

* Click the Add button to display the Select Users, Computer, or Groups dialog box.

* Click the Object Types button to display the Object Types dialog box, click to enable Computers , and then click OK .

* Enter the name of the computer for which the Routing Service or Directory Service Integration feature will be installed, click Check Names , and then click OK .

* Enable the following permissions for this computer object:

* Allow Read

* Allow Write

* Allow Create all child objects

* After enabling these permissions, click Advanced to display the Advanced Security Settings for Servers dialog box.

* Select the computer object from the list of permission entries, and then click the Edit button.

* Select Thisobject and all descendant objects from the Apply to drop-down list, and then click OK .

* Click OK to close the Advanced Security Settings for Servers dialog box.

* Click OK to close the Server Properties dialog box.

**## To grant the Network Service account the Create MSMQ Configuration Objects permission to the computer object in Active Directory Domain Services before installing the Directory Services Integration feature on a computer that is a domain controller**

* Click Start , point to Programs , point to Administrative Tools , and then click Active Directory Users and Computers to open Active Directory Users and Computers .

* Click the View menu and click to enable the options for Users, Groups, and Computers as containers and Advanced Features 

* Click to expand the Domain container for the domain, click to expand the Computers container, right-click the computer object on which the Directory Services Integration feature is being installed, and then click Properties to display the computer properties dialog box.

* Click to select the Security tab of the computer properties dialog box.

* Click the Advanced button to display the Advanced Security Settings for <computer> dialog box.

* Click the Add button to display the Select User, Computer, or Group dialog box.

* Type Network Service into the Enter the object name to select edit box. Click Check Names , and then click OK .

* Click to enable Allow for the Create MSMQ Configuration objects permission, and then click OK to close the Permissions Entry for <computer> dialog box.

* Click OK to close the Advanced Security Settings for <computer> dialog box.

* Click OK to close the computer properties dialog box.



