Oliot Application Level Event (Oliot-fc)
========================================
Table of Contents
--------
 * [Introduction](#introduction)
 * [User Guide](#user-guide)
   * [Server Installation](#server-installation)
   * [Reader Initiated Connection](#reader-initiated-connection)
   * [Configure Server using Client](#configure-server-using-client)
   * [Configure Logical Reader Using LRSpec XML](#configure-logical-reader-using-lrspec-xml)
   * [Configure Event Cycle Using ECSpec XML](#configure-event-cycle-using-ecspec-xml)
   * [Configure Tag Memory Using TMSpec XML](#configure-tag-memory-using-tmspec-xml)
   * [Configure Command Cycle Using CCSpec XML](#configure-command-cycle-using-ccspec-xml)
 * [Developer Guide](#developer-guide)
   * [Download & Compilation](#download--compilation)
   * [Setting up Development Environment Using Eclipse](#setting-up-development-environment-using-eclipse)
   * [Source Code Structure](#source-code-structure)

Introduction
------------
Oliot-fc is an implementation of EPCglobal application level events (ALE) interface which provides APIs for filtering and grouping radio frequency identification (RFID) based data.  
Oliot-fc is forked from the Fosstrak Filtering and Collection project. The objective of this fork is to develop EPCglobal-architecture-based IoT platform under the vision of Auto-ID Lab Korea, KAIST.

![thumbnail](wiki/images/ale.png)

In Oliot, oliot-fc is located in the middleware position as shown above. Extending the idea of ALE middleware, we will generalize Oliot-fc middleware role to process stream-based raw data from various devices to generate refined high-level events following GS1 standard. In order to achieve this goal, we are planning to integrate various sensor network protocols (e.g. Zigbee, 6LoWPAN, RESTful device) and other IoT platforms (e.g. MQTT, and AllJoyN). The data from these various devices is abstracted to a concept of stream, for which we will develop stream processing feature. 

In the current stage, we developed Oliot filtering and collection to implement ALE interface fully based on Fosstrak fc project. We compared ours with Fosstrak in the following table. We developed newly 3 APIs: Writing API, Tag Memory API, Access Control API, and developed reader initiated connection feature for IoT use case.

![thumbnail](wiki/images/fc-comparison.png)


There are 4 projects in Oliot-fc.  

 * fc-client
   * ALE client program for Oliot-fc. It includes Java Swing based user interface. We added API example class to use Writing, Tag Memory, and Access Control API. Swing-based user interface to use newly implemented features is our future work on this project.
 * fc-commons
   * Oliot-fc common components such as web service components, and serializer/deserializer utilities. We added serializer and deserializer utils for TMSpec API, Writing API. 
 * fc-server
   * A main server project of Oliot-fc. Its role includes processing requests from ALE clients, accepting reader connections, generating reports and so on. We implemented newly supported features in this project. 
 * fc-webclient
   * ALE web based client program for Oliot-fc. The compiled binaries can be embedded to the servlet container Tomcat, and they can be access by web browser. There is no modification on this project, but we will implement web based client for Writing, Tag Memory, and Access Control API as our future work.
  

User Guide
----------
### Server Installation
You have to check prerequisite before you start.  
* JVM installed  
* Tomcat installed  

You can install the Oliot-fc server as follows.  
1. Download oliot-fc web archive file (.war) from http://gs1oliot.github.io/oliot-fc/fc-server-1.0.0.war  
2. Copy oliot-fc web archive file (.war) to Tomcat directory ‘webapps’  
3. Start the tomcat  

### Reader Initiated Connection
If you want your RFID readers to connect to the Filtering and Collection (F&C) server in a reader-initiated way, you have to do it before you configure. The following example is Motorola FX7400 case.  

![fc-img1](wiki/images/oliot-fc-img1.gif)

If you want to modify an accepting port, please refer to the following file  
`$CATALINA_HOME/webapps/fc-server-{VERSION}/WEB-INF/classes/LLRPAdaptorConfig.properties`

Then, change the following to another one.  
`readerAcceptorPort=5084`

Oliot Filtering and Collection server will define LLRP specifications to LLRP Readers when they connect. If you want to configure LLRP specifications as you want, please put your customized LLRP specification files to the following directory.  
`$CATALINA_HOME/webapps/fc-server-{VERSION}/WEB-INF/classes/llrp/`

Then, change the following in the file above (LLRPAdaptorConfig.properties). You can specify names of LLRP specification files. They are defined in the order they are placed.  
`llrpSpecFiles=SET_READER_CONFIG_KEEPALIVE.xml, DELETE_ROSPEC1.xml, ADD_ROSPEC1.xml, DELETE_ACCESSSPEC3.xml, ADD_ACCESSSPEC3.xml, ENABLE_ACCESSSPEC3.xml, ENABLE_ROSPEC1.xml`

### Configure Server using Client
You have to check prerequisite before you start.  
* JVM installed
* Set Oliot Development Environment (From Developer Guide)

You can call ALE APIs programmatically referring to the API example.

`fc-client/src/main/java/kr/ac/kaist/resl/ApiExampleWithLogin.java`

In order to execute it, you need Maven dependencies of fc-client project. Please refer to the dependency part of fc-client/pom.xml.

Refer to static member String `userId`, and `password`. They are used for login. The default password of admin is `admin` and `1111`. If you need to login with another username and password, please change them to others. (You can set admin password in adminPassword property of the file $CATALINA_HOME/webapps/fc-server-{VERSION}/WEB-INF/classes/ale.properties)

The following 5 methods are for creating ALE service proxies.

`createAle(String address)`
`createAlecc(String address)`
`createAletm(String address)`
`createAlelr(String address)`
`createAleac(String address)`

After proxy creation, you can call ALE methods to the proxy. For example,

`List<String> listEC = ale.getECSpecNames(new org.fosstrak.ale.wsdl.ale.epcglobal.EmptyParms()).getString();`





### Configure Logical Reader Using LRSpec XML
There are two ways to define Logical Reader XML. One is to define a physical reader to a logical reader, and the other is to define several logical readers to a composite logical reader. The former example is at http://gs1oliot.github.io/oliot-fc/LRSpec_Physical.xml. MAC address or EPC of LLRP Reader should be specified in PhysicalReaderId property.  
The latter example is at http://gs1oliot.github.io/oliot-fc/LRSpec_Composite.xml. This LRSpec means that this logical reader is a composite reader which consists of the logical readers Reader5, and Reader6.

### Configure Event Cycle Using ECSpec XML
Components of ECSpec can be categorized into three parts: Logical Readers, Boundary Specification, and Report Specification.  
Logical Readers is to specify readers from which RFID data comes. Boundary Specification is to specify starting/stopping constraints for the event cycle. Report Specification is to specify filtering and grouping pattern.  
Example is at http://gs1oliot.github.io/oliot-fc/ECSpec_Complete.xml. This event cycle is handling RFID data from Logical Reader 1 and reporting ALE reports every 20000 ms. It reports GID tags which starts with company prefix 203907500. Their report output is to include both 96-bits data in the address whose memory bank is 1, and offset is 32, and data in the field temperature which was specified by TMSpec API. 

### Configure Tag Memory Using TMSpec XML
TMSpec API specifies a logical concept of field which means location of information in tag memory. There are two subclasses of TMSpec: TMFixedFieldListSpec, and TMVariableFieldListSpec. But only TMFixedFieldListSpec is supported currently.  
An example of TMFixedFieldListSpec is at http://gs1oliot.github.io/oliot-fc/TMFixedFieldListSpec.xml. It defines two fields: temperature and humidity. The temperature field is defined as 32-bit data which is located in memory bank 3 and its offset 0. The humidity field is defined as 32-bit data which is located in memory bank 3, its offset 32. Both fields are considered to have unsigned integer datatype and translated to decimal format in the ALE report.

### Configure Command Cycle Using CCSpec XML
Components of CCSpec are similar to ECSpec. The difference is that we specify the writing operation. 
The example is at http://gs1oliot.github.io/oliot-fc/CCSpec.xml. In cmdSpec parts, we can specify the writing operation. This CCSpec means that we will write the data ffaa ffaa aaff aaff to the 8-byte tag memory whose address is located in memory bank 3 and offset 0.
(According to the ALE specification, @3.4.0 should have meant 4 bit memory. We developed according to the specific physical reader, so the result may be different)

### Access Control Using External Fortress RBAC Server

if $CATALINA_HOME/webapps/fc-server-{VERSION}/WEB-INF/classes/ale.properties has the following attribute,

`fortress.enable=false`

then, Access Control API works based on the local role based access controller. In this case, we can use the attribute

`admin.password=1111`

to configure admin password.


If the attribute fortress.enable is set to true, then the access control information is retrieved from the external Fortress RBAC server. The setting for the server is at `$CATALINA_HOME/webapps/fc-server-{VERSION}/WEB-INF/classes/fortress.properties` You can specify the server IP and port number using the attribute `host` and `port`, respectively.


When you set up the Fortress RBAC server, you can install Fortress to Linux server using http://www.jts.us/iamfortress/guides/README-QUICKSTART.html. After installation of Fortress, you can start and stop Fortress daemon using the command

`sudo ./b.sh start-slapd`
`sudo ./b.sh stop-slapd`

After that, you should configure the Fortress server using Apache Directory. You can connect to it with the following arguments.

BIND DN or user: cn=Manager,dc=jts,dc=us
Bind password: secret


You should add ou=fc-server below ou=OS-P and ou=fc-client below ou=OS-U as follows.

![thumbnail](wiki/images/fortress_setting.png)




Developer Guide
---------------
This section is for the developers.

### Download & Compilation
You have to check prerequisite before you start.  
* JVM installed  
* Git installed  
* Maven installed  

You can download the source code of Oliot-fc from the Github repository via the git command ‘git clone’  
`$ git clone https://github.com/gs1oliot/oliot-fc.git`

You now got the Oliot-fc source code in the subdirectory ‘oliot-fc’. Move to the directory.  
`$ cd oliot-fc`

Oliot-fc is Maven project, so you can compile it with maven command. The following command is for cleaning up binaries, building up new binaries, and installing them to the maven local repository.  
`$ mvn clean install`

![fc-img3](wiki/images/oliot-fc-img3.png)

You can check compiled binaries in the following directories.  
`fc-server/target/fc-server-{version}.war`

### Setting up Development Environment Using Eclipse
You can setup the development environment with Eclipse. 

1. Go to the directory ‘oliot-fc’  
`$ cd oliot-fc`

2. Convert Oliot-fc Maven project to Eclipse project  
`$ mvn eclipse:eclipse`

![fc-img4](wiki/images/oliot-fc-img4.png)


3. Import as Existing Project in Eclipse  
You can import the converted project in the Eclipse IDE.

![fc-img5](wiki/images/oliot-fc-img5.png)

![fc-img6](wiki/images/oliot-fc-img6.png)

If you successfully imported, the project explorer displays the 4 projects as follows without any compilation error.


![fc-img7](wiki/images/oliot-fc-img7.png)

### Source Code Structure
Oliot-fc server is designed as follows.

![fc-img8](wiki/images/oliot-fc-img8.png)

#### HTTP/SOAP Endpoint  
At HTTP/SOAP Endpoint part, there is a logic to process 5 APIs of ALE requests. Each request is checked by Access Control whether client identity has enough authority to execute the API. If so, the request is sent to components which are responsible for processing the request.

#### Access Control  
Access control part is responsible for checking client’s authority to execute the request. It refer to external role based access control (RBAC) server for checking authorities. It communicates with the server via Fortress protocol. (http://iamfortress.org/overview)

#### Filtering and Collection  
Filtering and Collection part is responsible for processing reading, writing API, and TMSpec API. For reading API, it generates Event Cycle and Report Generator for ECSpec. For writing API, it generates Command Cycle and Report Generator for CCSpec. It has also Symbolic Field Repository which stores symbolic field information derived from the Tag Memory Specification (TMSpec). When Report Generator component creates the ALE report, it refers to the symbolic field repository so that any data with symbolic field is processed. Created ALE reports are sent to the subscriber or ALE clients by Subscriber Output Channel component.

#### Logical Reader Abstraction  
Logical Reader Abstraction part is responsible for processing logical reader API. It registers the Logical Reader component according to defined LRSpec. Logical Reader components are managed by Logical Reader Manager. 
Logical Reader component sends LLRP data to Event Cycle or Command Cycle. The relationship between Event Cycle (Command Cycle) and Logical Reader is Observer Pattern. When ECSpec (CCSpec) is defined, Event Cycle (Command Cycle) is created and registered to Logical Reader as an observer. 

#### Physical Reader Connection  
Physical Reader Connection part is responsible for managing reader connections. When LRSpec for the physical reader is defined, ALE creates LLRP Adaptor component. For reader initiated connection, Physical Reader Acceptor components accept the LLRP connection from the reader. 
The relationship between Logical Reader and LLRP Adaptor components is Adapter Pattern. There may be heterogeneous readers such as LLRP, reader protocol (RP), and Hardware Abstraction Layer (HAL) reader. These heterogeneous readers are adapted to Logical Reader component. 