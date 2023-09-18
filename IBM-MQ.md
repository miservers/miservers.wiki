**Table Of Contents**
- [Installing IBM MQ](#installing-ibm-mq)
- [Configuration](#configuration)
	- [Queue Manager](#queue-manager)
	- [Channels](#channels)
	- [Authentication](#authentication)
	- [Authorization](#authorization)
	- [Active/Passive multi-instances](#activepassive-multi-instances)
	- [Commands](#commands)
- [MQSC : MQ Script Commands](#mqsc--mq-script-commands)
- [MQ Explorer](#mq-explorer)
- [Websphere MQ](#websphere-mq)

### History
- 2014: IBM MQ 
- 2002: Websphere MQ
- 1993: MQ Series

**Intalling IBM MQ**
-------------------
Environment : IBM MQ 9.3, Centos 7.4


### Installing IBM MQ 
1. Creating user/group
	
		$ groupadd mqm
    	$ useradd -g mqm -m -d /opt/mqm mqm

2. Prepare the FS  
must be done properly for a production installation. See the manual.

3. Unzip the file

		$ tar xvf 9.3.0.0-IBM-MQTRIAL-LinuxX64.tar.gz
	
4. Accept Licence

		$ cd  MQServer
		$ ./mqlicense.sh

5. Installing the IBM MQ
		
		$ rpm -Uvh MQSeries*.rpm

**Configuration**
--------------------------------

### Queue Manager
It is the Runtime that provides a logical container for message queue. It is also responsible for tranfering data to other queue managers using Channels.

**Create a Queue Manager**

	$ su - mqm
	$ crtmqm PROD_QM1

Create a QM with options:

	$ crtmqm -ld /path/to/logs -md /path/to/qmgrs PROD_QM1

Some Options for crtmqm:   
* -md : data files Directory, by default '/var/mqm/qmgrs'
* -ld : directory for data log files.
* -p : port. Default 1414
* -u : dead letter queue, for undeliverable messages. Dafault SYSTEM.DEAD.LETTER.QUEUE

Let's take a look at  /var/mqm/**mqs.ini**:

		QueueManager:
		   Name=PROD_QM1
		   Prefix=/var/mqm
		   Directory=PROD_QM1
		   InstallationName=Installation1

**Start the QM**

	$ strmqm PROD_QM1

**Dispaly the Status of the QM** 
	
	$ dspmq -m PROD_QM1
		QMNAME(PROD_QM1)        STATUS(Running)

**Stop the QM**    	 

	$ endmqm PROD_QM1

### Channels
Channels are a communication link, used to connect Client to queue manager , or QM to QM.

There are two types of channels
1. **Message Channels**: 
	- link between two queue managers using MCA(Message Channel Agent). 
	- Both channels at the two QMs should have the __same name__

	- TCP/IP is widely used.

	Subtypes of the Message Channels:  
		
	1.1 **Sender -Receiver channel**  
	1.2 **Server - Requester channel**: Used to send messages from one QM to other QM.   
	
	Server:

		DEFINE CHANNEL ('channel.name') CHLTYPE(SVR) DESCR('description') TRPTYPE(TCP) XMITQ(xmitq.name) CONNAME('hostname(portno)')
	
	Requester:

		DEFINE CHANNEL ('channel.name1') CHLTYPE(RQSTR) DESCR('description') CONNAME('hostname(portno)')

	1.3 **Cluster sender - Receiver channel**  

2. **MQI Channels**: used to connect a IBM MQ Client to a Queue manager or IBM MQ Server.

	Server:

		DEFINE CHANNEL ('channel.name') CHLTYPE(SVRCONN) DESCR('description')

	Client:

		DEFINE CHANNEL ('channel.name') CHLTYPE(CLNTCONN) CONNAME('hostname(portno)') TRPTYPE(TCP) DESCR('description')

**Start/Stop Channels**

Two ways:

1. via runmqlsr

	$ runmqlsr -t tcp -m PROD_QM1

2. via MQSC

	START CHANNEL(PROD.ADMIN.SVRCONN)


### Authentication
There are 2 auth types(AUTHTYPE attribute):
* IDPWOS: the queue manager uses the local operating system to authenticate the user ID and password.
* IDPWLDAP: the queue manager uses an LDAP server to authenticate the user ID and password. 

```
display qmgr CONNAUTH

DISPLAY CHLAUTH(*)
   CHLAUTH(SYSTEM.ADMIN.SVRCONN)           TYPE(USERMAP)
   CLNTUSER(ABSAFAR)                       MCAUSER(MQADMIN)
   

ALTER QMGR CONNAUTH(SYSTEM.DEFAULT.AUTHINFO.IDPWOS)
     DEFINE AUTHINFO(SYSTEM.DEFAULT.AUTHINFO.IDPWOS) +
     AUTHTYPE(IDPWOS) +
     FAILDLAY(10) +
     CHCKLOCL(OPTIONAL) +
     CHCKCLNT(REQUIRED)

REFRESH SECURITY TYPE(CONNAUTH)


```

setmqaut -m MYQMGR -t qmgr -p myuser +connect +inq +dsp

setmqaut -m QM_ORANGE -t qmgr -p safar +connect +inq +dsp

setmqaut -m QM_ORANGE -n Q1 -t q -g mqm +get +put +browse +inq

setmqaut -m QM_ORANGE -n Q1 -t q -g mqm +get +put +browse +inq

Dump authorisation

	dmpmqaut -m QM_ORANGE                        ;dump all 
	dmpmqaut -m QM_ORANGE -n MYAPP.JMS.SVRCONN   ;dump a profile(ie channel) auth
	
	
-- https://engineeernitesh.blogspot.fr/2017/02/mq-error-2035-mqrcnotauthorized-or.html

### Authorization
https://webspheremqadministrator.blogspot.fr/2014/06/how-to-configure-websphere-mq.html
    
    $ setmqaut -m QM_ORANGE -n a.* -t queue -p anass +all
    
    $ runmqsc QM_ORANGE
    DISPLAY CHLAUTH(*)
    

### Active/Passive multi-instances
See [this technote](https://www.ibm.com/support/pages/node/6985543) 


### Commands

	$ dspmqver				; display the version of MQ
	$ dspmq					; check status of queue managers
	$ endmqm -i QM_ORANGE	; shutdown immediate of qm

**MQSC** : MQ Script Commands
-----------------------------------
The tool **runmqsc** runs scripts on the queue manager.

Example of Create a Local queue:

1. Start the script tool (su - mqm)

		$ runmqsc PROD_QM1

2. Create the a local queue LQ1

		DEFINE QLOCAL(LQ1)

3. End

		END

**Syntax of MQSC Commands**   

	Command OBJECT(name) PARAM1(value1) PARAM2(value2) ...

	Commands: ALTER, CLEAR, DEFINE, DELETE, DISPLAY, END, ...
	Objects : AUTHINFO QREMOTE CHANNEL QUEUE  CONN PROCESS SERVICE  LISTENER, QALIAS, ...

Examples of MQSC

	DISPLAY CHANNEL(*) ALL  --> Diplay all columns of all channel      
	DISPLAY CHANNEL(*) CHLTYPE TRPTYPE --> display only columns name, chltype and trptype


**MQ Explorer**
------------------------------------
Env: Ubuntu 20.04 

**Installating MQ Explorer**

	$ tar xvf ....tar.gz
	$ ./Setup.bin ( as root)


**Connect MQ Exlorer to a remote Queue Manager**

1. Create a new Server Channel 

	DEFINE CHANNEL(PROD.ADMIN.SVRCONN) CHLTYPE(SVRCONN)

	DISPLAY CHANNEL(PROD.ADMIN.SVRCONN) 

2. Authentication by user/passwd

	$ useradd -g mqm mqadmin
	
	SET CHLAUTH(PROD.ADMIN.SVRCONN) TYPE(BLOCKUSER) USERLIST('nobody')
	SET CHLAUTH(PROD.ADMIN.SVRCONN) TYPE(USERMAP) CLNTUSER(jadmin) USERSRC(MAP) MCAUSER(mqadmin)
	REFRESH security

	DISPLAY CHLAUTH(PROD.ADMIN.SVRCONN)


**Websphere MQ**
----------------------------------

### Queue Manager
----
Connect using user **mqm**

#### Create a Queue Manager

    crtmqm  QM_ORANGE
    
#### Files

    qm.ini: /var/mqm/qmgrs/QM_ORANGE/qm.ini
    /var/mqm	gestionnaire et files
    /var/mqm/log	logs des gestionnaires	
	/usr/lpp/mqm	code MQSERIES AIX
    /opt/mqm	code MQSERIES HP-UX ou Sun Solaris


#### Logs
Windows: C:\Program Files\IBM\WebSphere MQ\log\qmgr

UNIX: /var/mqm/log/
     /var/mqm/errors/AMQERR01.LOG

#### Start/Start Queue Manager

    strmqm QM_ORANGE
    endmqm QM_ORANGE

    $ ps -ef | grep mqm
      mqm      13934  2298   /opt/mqm/bin/amqzxma0 -m QM_ORANGE -u mqm


#### Create a Local Queue
    runmqsc QM_ORANGE
    define qlocal (Q1)

#### Display QMGR

    dspmq


#### Start MQSC for queue manager QMGR1

    runmqsc QM_ORANGE


#### Create a Test Queue

    define qlocal(TESTQ)
    display qlocal(TESTQ)
    end


Send and Read a message: using Sample programs(**MQSeriesAMS-*.rpm**)

    cd samp/bin/
    ./amqsput TESTQ QM_ORANGE  ; put message test in queue 
    ./amqsbcg TESTQ QM_ORANGE  ; display headers
    ./amqsget TESTQ QM_ORANGE  ; get and remove message from queue


#### Listener

    runmqsc QM_ORANGE
    
    DEFINE LISTENER(QM_ORANGE.lsnr) TRPTYPE(tcp) PORT(1414) IPADDR(192.168.93.107)
    START LISTENER(QM_ORANGE.lsnr)
    end    
    
    ps -ef | grep runmqlsr
    mqm       3135  2643 /opt/mqm/bin/runmqlsr -r -m QM_ORANGE -t TCP -p 1414 -i 192.168.93.107
    
    ; to delete a listener
    DELETE LISTENER(QM_ORANGE.lsnr)

Stop/Start Listener

	display LISTENER(*)
	START LISTENER(QM_ORANGE.lsnr)


	runmqlsr -m QM_ORANGE -t TCP -p 1414
    endmqlsr -m QM_ORANGE

Same listMQ Explorerener can service multiple queue managers,
	
#### Channel 
Communication between queue managers relies on a channel. A channel is uni-directional; a second channel is required to return data.

The server-connection channel, called SYSTEM.ADMIN.SVRCONN,must exist on every remote queue manager 
you need to manage using MQ explorer 

    display CHANNEL(SYSTEM.DEF.SVRCONN)
	display CHANNEL(*)
	
    DEFINE CHANNEL(SYSTEM.ADMIN.SVRCONN) CHLTYPE(SVRCONN)
    start channel(SYSTEM.ADMIN.SVRCONN)

    DEFINE CHANNEL(MYAPP.JMS.SVRCONN) CHLTYPE(SVRCONN)
    start channel(MYAPP.JMS.SVRCONN)

    end
    
	
#### DISPLAY
```
$ runmqsc QM_ORANGE
DISPLAY

DISPLAY QM_ORANGE 
   QMNAME(QM_ORANGE)                       ACCTCONO(DISABLED)
   ACCTINT(1800)                           ACCTMQI(OFF)
   CRDATE(2017-10-24)                      CRTIME(22.27.40)
   MAXMSGL(4194304)                        MAXPROPL(NOLIMIT)
   MAXPRTY(9)                              MAXUMSGS(10000)
   ...

dis qmgr
   
display LISTENER(*)	
display LISTENER(QM_ORANGE.lsnr)

display CHANNEL(SYSTEM.DEF.SVRCONN)
display CHANNEL(*)
	
```
    
### Miscs
Problem MQExplorer: Access no permitted. You are not authorised to perform this operation. (AMQ4036)  
    $ runmqsc QM_ORANGE
    SET CHLAUTH(*) TYPE(BLOCKUSER) USERLIST('nobody','*MQADMIN')
    SET CHLAUTH(SYSTEM.ADMIN.*) TYPE(BLOCKUSER) USERLIST('nobody')
see: <http://www-01.ibm.com/support/docview.wss?uid=swg21577137>


Convert rpm to deb using **alien**: /!\ not compatible with websphere mq

    apt install alien
    sudo alien *.rpm

## Tutorial: Create the MQ objects for connectivity on a Linux server
Check the version of MQ:
	
	$ dspmqver

Create the QM_ORANGE  queue managers

	crtmqm QM_ORANGE	

Start the QM_ORANGE  queue managers:
	
	strmqm QM_ORANGE	


Check the status of the queue managers:

	$ dspmq	-m QM_ORANGE
	
Create the required objects under the QM_ORANGE queue manager:

	$ runmqsc QM_ORANGE	
	
	Define the local queue:
	DEFINE QL(Q1.IN.QL)
	
	Define the channel:
	DEFINE CHANNEL(MY.JMS.SVRCONN) CHLTYPE(SVRCONN)
	
	Define the listeners:
	DEFINE LISTENER(QM_ORANGE.LIS) TRPTYPE(TCP) PORT(1414) CONTROL(QMGR)
	
	Start the listener:
	START LISTENER(QM_ORANGE.LIS)
	
Create the client-connection channel for QM_ORANGE  queue manager:
	
	DEFINE CHANNEL(MY.JMS.SVRCONN) CHLTYPE(CLNTCONN) CONNAME('192.168.56.101(1414)') QMNAME(QM_ORANGE)

Provide the authorizations for the QM_ORANGE queue manager for the Integration node to connect to the queue manager:
	useradd -g web -G mqm wlsadm
	setmqaut -m QM_ORANGE -t qmgr -p wlsadm +connect
	setmqaut -m QM_ORANGE -n Q1.IN.QL -t q -p wlsadm +inq +get

Ensure that all authorizations reflect the queue manager that is being used:
		
	REFRESH SECURITY		
	
	
- See: https://www.ibm.com/developerworks/websphere/library/techarticles/1602_movva-trs/1602_Movva.html
	
	
	
## Docs
----
- WQM tutos: https://www.ibm.com/support/knowledgecenter/en/SSFKSJ_7.5.0/com.ibm.mq.explorer.doc/bi00112_.htm
- https://webspheremqadministrator.blogspot.fr/2014/06/part-iv-websphere-mq-interview-questions.html
- https://webspheremqadministrator.blogspot.fr/2014/06/how-to-configure-websphere-mq.html
- Ref: https://www.ibm.com/support/knowledgecenter/en/SSFKSJ_8.0.0/com.ibm.mq.pro.doc/q001010_.htm
- Install WMQ: https://www.ibm.com/support/knowledgecenter/en/SSFKSJ_8.0.0/com.ibm.mq.explorer.doc/bi00258_.htm
- https://webspheremq.wordpress.com/category/mq-administration/tutorials/
- [Case Study](http://www.webspheretools.com/sites/webspheretools.nsf/docs/
      mq%20tutorial.%20mq%20intercommunication.%20queue%20local%20and%20queue%20remote%20example!opendocument)

