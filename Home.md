
***
# Purpose

This page lists down the steps to port an existing InstaMsg-application on a new device.   
In particular, this page lists down the steps to port following two apps ::

* **publisher**, which publishes MQTT-messages on a topic.
* **subscriber**, which subscribes on the same topic, and receives the messages whenever **publisher** publishes MQTT-messages on that topic.

Following is the flowchart-schematic of the message-flow we intend to setup, after our new-device is integrated :<br/><br/>![](https://6a7cffd1a302fb797d37-6602ad2a572248d2c09bffcd69af7d78.ssl.cf2.rackcdn.com/InstaMsg-Hello-World%20Communication.jpg)

During the process of porting the above, the InstaMsg-Kernel would be prepared.
Thereafter, the same InstaMsg-Kernel code would be usable by any app. 

In other words, after we have successfully completed the above "Hello World" device-communication-scenario, none of the other apps need to worry about implementing the device-specific InstaMsg-Kernel code.


# Overview of the code-architecture

Every application-code is divided into two categories ::

* **Common** code, which is completely device-agnostic.     
    The device-implementors must not worry of this section.

* **Device-Specific** code, which needs to be implemented per-device.      
    This code is primarily concerned with the following interface-implementations      
    * **Socket/Network/Connectivity functionality**, that allows the device to connect to the Internet.       
    * **Logging functiality**, that helps us track what the binary is doing :)     
    * **Timing functionality** (mainly providing a minimal delay-method)

    Above is required, because as per [Embedded-Java-Wikipedia](https://en.wikipedia.org/wiki/Embedded_Java#Embedded_Device_Configuration_API_from_E-S-R_consortium), only a particular set of packages are guaranteed to be present on every device.

    Also, some devices might have a SIM-card-based-GPRS-interface to connect to Internet, while some might have a vanilla wifi-module embedded on the SOC.    

    Some devices might possess a full-fledged file-system built-in, while some might only possess the luxury of a UART-based-serial-logger.     

    Nearly every device (at least in the embedded-world) has its own unique way to provide timing-functionalities.

So, all in all, in the process of porting, we will be concerned in implementing the **Device-Specific** code for the device in hand.  
 


### Important things to know

* **Common** code is **mostly primitive, with only java.io and java.lang packages being required as part of runtime**.   

 Again, as per [Embedded-Java-Wikipedia](https://en.wikipedia.org/wiki/Embedded_Java#Embedded_Device_Configuration_API_from_E-S-R_consortium), the device is expected to contain java.io and java.lang as part of runtime. If not, please contact SenseGrow Inc.


* **Common** code is **100% Single-Threaded Code**. 

 This is in keeping with the mantra of sticking to bare-metal code (because multi-threading libraries are very device-specific, with some devices not having the luxury of multi-threading at all).

* **Device-Specific** code-implementors are free to choose whatever libraries they desire.

 The only thing that should be remembered is that the entry- and exit-points of every device-specific code-method must be wrapped in a pseudo-synchronous context. 

 For example, a device might choose to implement a method *get_modem_serial_number* through a AT-command which responds in an (asynchronous) interrupt-driven manner. This is fine, as long as the **Common** driver/callee code receives the result of *get_modem_serial_number* in a pseudo-synchronous manner.

# Steps



##1)
Clone the repository

`git clone https://github.com/InstaMsg/instamsg-java.git`  
`cd instamsg-java`

This code is an eclipse-project, so it may be imported into eclipse.
Anyhow, any other IDE, or even command-line will work perfect too.



##2)
Create a folder for the new-device, in which the **Device-Specific** code will be implemented.  

`cp -r device/stub/ device/testDevice`



##3)
Correct the package-names at the top (if required) on each file present in **device/testDevice**.     
In particular, the top-line will be needed to be changed from 

`package device.stub.instamsg;`   

to

`package device.testDevice.instamsg;`  



##4)
In **config/DeviceConstants.java**, change the line

`public static final String DEVICE_NAME     =   "";`   

to

`public static final String DEVICE_NAME     =   "testDevice";` 



##5) 
Add the following in **config/ModulesProviderFactory.java**

`else if(device.equals("testDevice")){     
	return new device.testDevice.instamsg.ModulesProvider();    
}`   



##6) (Only applicable for GSM-devices)  
In **config/DeviceConstants.java**, change the line

`public static final boolean GSM_DEVICE     =   false;`   

to

`public static final boolean GSM_DEVICE     =   true;`  




##7)  
Now, before we can run anything, we need a "logger", by which we can track what the binary is doing.

(Unfortunately), this section is in **Device-Specific** section, and the device will have to implement the logging interface.

So, following methods need to be implemented in **device/testDevice/instamsg/DeviceLogger.java**

`public void initLogger()`    
`public ReturnCode loggerWrite(byte[] buffer, int len)`    
`public void releaseLogger()`    

Please see **device/linux/instamsg/DeviceLogger.java** for example-implementations.

 

##8)
Also, the following methods need to be implemented in **device/testDevice/instamsg/DeviceTime.java**, else there will be hangs/NLPs ::

* `public void initGlobalTimer()`  
* `public long getMinimumDelayPossibleInMicroSeconds()`  
* `public void minimumDelay()`  
* `public long getCurrentTick()`

Please refer **device/linux/instamsg/DeviceTime.java** for example-implementations.


##9)
Also, the following methods need to be implemented in **device/testDevice/instamsg/DeviceConfig.java**. This is required because the device needs to store certain secret-information, for it to enable to connect to the InstaMsg-Server.

* `public void initConfig()`  
* `public String getConfigValueFromPersistentStorage(String key)`  
* `public ReturnCode saveConfigValueOnPersistentStorage(String key, String json)`  
* `public ReturnCode deleteConfigValueFromPersistentStorage(String key)`

Please refer **device/linux/instamsg/DeviceConfig.java** for example-implementations.

##10)
Lastly, implement the following method in **device/testDevice/instamsg/DeviceMisc.java**

`public String getDeviceUuid()`  

**The above method must return a truly-universally-unique-value for each device.**

Let's say, above method provides the following values for our two instances of testDevice ::

* Instance-1 ==> TEST-DEVICE:UUID:Key-1
* Instance-2 ==> TEST-DEVICE:UUID:Key-2

##11)

Provision the above two devices, using the corresponding value returned from step-9 as the **provisioning-id**. Please refer the following link for provisioning-details ::

[Provisioning Device On InstaMsg-Server](https://docs.google.com/document/d/1Xqg0x25X1Nn_TkuZ90ZCQuBAOq75qIvZyntXyqz1JaA/edit?usp=sharing)

Please remember to specifiy the following, while provisioning the client-devices ::

* Instance-1 (provisioning-id = *TEST-DEVICE:UUID:Key-1*) must have *listener_topic* as one of the Sub-topics.
* Instance-2 (provisioning-id = *TEST-DEVICE:UUID:Key-2*) must have *listener_topic* as one of the Pub-topics.

Let's say, after provisioning, following client-ids are returned ::

* Instance-1 ==> d0f52040-a890-11e4-bf6e-404014d5dd81
* Instance-2 ==> 2ebb9430-aa9d-11e4-a4c6-404014d5dd81


##12)
Now with logger- and timer-interfaces implemented, run the main-function of "subscriber" app.

It gives failure logs as below ::

`Device-UUID :: [TEST-DEVICE:UUID:Key-1]`    
`Socket not available at physical layer .. so nothing can be read from socket.`   
`CLEARING INSTAMSG !!!!`     
`COMPLETE [TCP-SOCKET] STRUCTURE, INCLUDING THE UNDERLYING MEDIUM CLEANED FOR HOST = [platform.instamsg.io], PORT = [1883].`    
`Device-UUID :: [TEST-DEVICE:UUID:Key-1]`     
`Socket not available at physical layer .. so nothing can be read from socket.`     
`CLEARING INSTAMSG !!!!`      
`COMPLETE [TCP-SOCKET] STRUCTURE, INCLUDING THE UNDERLYING MEDIUM CLEANED FOR HOST = [platform.instamsg.io], PORT = [1883].`     
`Device-UUID :: [TEST-DEVICE:UUID:Key-1]`    
`Socket not available at physical layer .. so nothing can be read from socket.`    
`CLEARING INSTAMSG !!!!`     
`COMPLETE [TCP-SOCKET] STRUCTURE, INCLUDING THE UNDERLYING MEDIUM CLEANED FOR HOST = [platform.instamsg.io], PORT = [1883].`   


##13)
Similarly, running the main-function of "publisher" app gives ::

`Device-UUID :: [TEST-DEVICE:UUID:Key-2]`    
`Socket not available at physical layer .. so nothing can be read from socket.`   
`CLEARING INSTAMSG !!!!`     
`COMPLETE [TCP-SOCKET] STRUCTURE, INCLUDING THE UNDERLYING MEDIUM CLEANED FOR HOST = [platform.instamsg.io], PORT = [1883].`    
`Device-UUID :: [TEST-DEVICE:UUID:Key-2]`     
`Socket not available at physical layer .. so nothing can be read from socket.`     
`CLEARING INSTAMSG !!!!`      
`COMPLETE [TCP-SOCKET] STRUCTURE, INCLUDING THE UNDERLYING MEDIUM CLEANED FOR HOST = [platform.instamsg.io], PORT = [1883].`     
`Device-UUID :: [TEST-DEVICE:UUID:Key-2]`    
`Socket not available at physical layer .. so nothing can be read from socket.`    
`CLEARING INSTAMSG !!!!`     
`COMPLETE [TCP-SOCKET] STRUCTURE, INCLUDING THE UNDERLYING MEDIUM CLEANED FOR HOST = [platform.instamsg.io], PORT = [1883].`   

##14)
As is evident in steps 11) and 12), there is no connectivity, hence none of the binaries are able to connect to InstaMsg-Server. So, we would need to implement the following methods in **device/testDevice/instamsg/DeviceSocket.java**

* `public void connectUnderlyingSocketMediumTryOnce()`  
* `public ReturnCode socketRead(byte[] buffer, int len, boolean guaranteed)`  
* `public ReturnCode socketWrite(byte[] buffer, int len)`    
* `public void releaseUnderlyingSocketMediumGuaranteed()`  

Please refer **device/linux/instamsg/DeviceSocket.java** for example-implementations.

#15)
If the implementation in 14) is secure, change the line in **config/DeviceConstants.java**,

`public static final boolean SSL_SOCKET     =   false;`   

to

`public static final boolean SSL_SOCKET     =   true;`  

##16) (Only applicable for GSM-devices)

For GSM devices, additional method needs to be implemented in **device/testDevice/instamsg/DeviceSocket.java** ::

`public String getLatestSmsContainingSubstring(String substring)`


##17)
On **first** instance of the particular testDevice, run the main-function of **subscriber** app, and following logs should be seen ::


`TCP-SOCKET UNDERLYING_MEDIUM INITIATED FOR HOST = [platform.instamsg.io], PORT = [1883].`    
`Device-UUID :: [TEST-DEVICE:UUID:Key-1]`    
`Received client-id from server via PROVACK [d0f52040-a890-11e4-bf6e-404014d5dd81]`    

`The special-topics value :: `    

`FILES_TOPIC = [instamsg/clients/d0f52040-a890-11e4-bf6e-404014d5dd81/files]`    
`REBOOT_TOPIC = [instamsg/clients/d0f52040-a890-11e4-bf6e-404014d5dd81/reboot]`   
`ENABLE_SERVER_LOGGING_TOPIC = [instamsg/clients/d0f52040-a890-11e4-bf6e-404014d5dd81/enableServerLogging]`    
`SERVER_LOGS_TOPIC = [instamsg/clients/d0f52040-a890-11e4-bf6e-404014d5dd81/logs]`    
`FILE_UPLOAD_URL = [/api/beta/clients/d0f52040-a890-11e4-bf6e-404014d5dd81/files]`    
`CONFIG_FROM_SERVER_TO_CLIENT = [instamsg/clients/d0f52040-a890-11e4-bf6e-404014d5dd81/config/serverToClient]`    


`Connected successfully to InstaMsg-Server.`    


`Not publishing empty-message to topic [instamsg/client/session]`    
`Not publishing empty-message to topic [instamsg/client/metadata]`     
`Not publishing empty-message to topic [instamsg/client/signalinfo]`     
`[CONFIG] Using value [180] for key [PING_REQ_INTERVAL] of type INTEGER`    
`Publishing message [{'key' : 'PING_REQ_INTERVAL',  'type' : '1',  'val' : '180',  'desc' : 'Keep-Alive Interval between Device and InstaMsg-Server'}] to topic [instamsg/client/config/clientToServer]`     
`Published successfully.`    

`[CONFIG] Using value [3] for key [COMPULSORY_SOCKET_READ_AFTER_MQTT_PUBLISH_INTERVAL] of type INTEGER`    
`Publishing message [{'key' : 'COMPULSORY_SOCKET_READ_AFTER_MQTT_PUBLISH_INTERVAL',  'type' : '1',  'val' : '3',  'desc' : 'This variable controls after how many MQTT-Publishes a compulsory socket-read is done. This prevents any socket-pverrun errors (particularly in hardcore embedded-devices'}] to topic [instamsg/client/config/clientToServer]`   
`Published successfully.`    

`Subscribing to topic [listener_topic]`    
`Subscribed successfully.`     

`SUBACK received for msg-id [3]`    
`Time to play ping-pong with server !!!`    
 
`PINGRESP received... relations are intact !!`     


**As is seen, the "subscriber" binary has successfully subscribed to "listener_topic" (confirmed by receipt of SUBACK), and will receive messages whenever someone publishes messages on this "listener_topic".**


##18)
On **second** instance of the particular testDevice, run the main-function of **publisher** app, and following logs should be seen ::
  
`Device-UUID :: [TEST-DEVICE:UUID:Key-2]`    
`Publishing message [Test 1] to topic [listener_topic]`    
`Published successfully.`    

`Received client-id from server via PROVACK [2ebb9430-aa9d-11e4-a4c6-404014d5dd81]`    

`The special-topics value :: `    

`FILES_TOPIC = [instamsg/clients/2ebb9430-aa9d-11e4-a4c6-404014d5dd81/files]`   
`REBOOT_TOPIC = [instamsg/clients/2ebb9430-aa9d-11e4-a4c6-404014d5dd81/reboot]`     
`ENABLE_SERVER_LOGGING_TOPIC = [instamsg/clients/2ebb9430-aa9d-11e4-a4c6-404014d5dd81/enableServerLogging]`    
`SERVER_LOGS_TOPIC = [instamsg/clients/2ebb9430-aa9d-11e4-a4c6-404014d5dd81/logs]`    
`FILE_UPLOAD_URL = [/api/beta/clients/2ebb9430-aa9d-11e4-a4c6-404014d5dd81/files]`     
`CONFIG_FROM_SERVER_TO_CLIENT = [instamsg/clients/2ebb9430-aa9d-11e4-a4c6-404014d5dd81/config/serverToClient]`     


`Connected successfully to InstaMsg-Server.`    


`Not publishing empty-message to topic [instamsg/client/session]`    
`Not publishing empty-message to topic [instamsg/client/metadata]`     
`Not publishing empty-message to topic [instamsg/client/signalinfo]`      
`[CONFIG] Using value [180] for key [PING_REQ_INTERVAL] of type INTEGER`    
`Publishing message [{'key' : 'PING_REQ_INTERVAL',  'type' : '1',  'val' : '180',  'desc' : 'Keep-Alive Interval between Device and InstaMsg-Server'}] to topic [instamsg/client/config/clientToServer]`    
`Published successfully.`    

`[CONFIG] Using value [3] for key [COMPULSORY_SOCKET_READ_AFTER_MQTT_PUBLISH_INTERVAL] of type INTEGER`    
`Publishing message [{'key' : 'COMPULSORY_SOCKET_READ_AFTER_MQTT_PUBLISH_INTERVAL',  'type' : '1',  'val' : '3',  'desc' : 'This variable controls after how many MQTT-Publishes a compulsory socket-read is done. This prevents any socket-pverrun errors (particularly in hardcore embedded-devices'}] to topic [instamsg/client/config/clientToServer]`    
`Published successfully.`     

`Doing out-of-order socket-read, as [3]  MQTT-Publishes have been done`    
`PUBACK received for msg-id [1]`     
`Time to play ping-pong with server !!!`     

`Publishing message [Test 2] to topic [listener_topic]`     
`Published successfully.`     

`PINGRESP received... relations are intact !!`     

`PUBACK received for msg-id [4]`     
`PUBCOMP received for msg-id [4]`     
`No pub/sub response received for msgid [1], removing..`     
`Publishing message [Test 3] to topic [listener_topic]`      
`Published successfully.`     

`PUBACK received for msg-id [5]`     
`PUBCOMP received for msg-id [5]`      
`Publishing message [Test 4] to topic [listener_topic]`     
`Published successfully.`     

`Doing out-of-order socket-read, as [3]  MQTT-Publishes have been done`   
`PUBACK received for msg-id [6]`    
`PUBCOMP received for msg-id [6]`    
`Publishing message [Test 5] to topic [listener_topic]`    
`Published successfully.`     

`PUBACK received for msg-id [7]`    
`PUBCOMP received for msg-id [7]`    
`Publishing message [Test 6] to topic [listener_topic]`    
`Published successfully.`    

`PUBACK received for msg-id [8]`    
`PUBCOMP received for msg-id [8]`   


##19)
Finally, back to **first** instance running the **subscriber**, we observe that the messages published from **publisher** are received on **subscriber** ::

`Test 1`  
`Test 2`  
`Time to play ping-pong with server !!!`  

`PINGRESP received... relations are intact !!`  

`Test 3`  
`Test 4`  
`Test 5`  

Note that following intermediate-logs like 

`Time to play ping-pong with server !!!`  
`PINGRESP received... relations are intact !!`  

 will be observed periodically, as this is a heartbeat-mechanism between the device-client and instamsg-server (via exchange of MQTT-PINGREQ and MQTT-PINGRESP messages).


#Conclusion

We have successfully deployed binaries (**subscriber** on Instance-1 of testDevice, and **publisher** on Instance-2 of testDevice), by simply implementing the following interfaces

* Logging-Interface
* Timing-Interface
* UUID-generator-Interface
* Networking-Interface

#Optional-Kernel-APIs

### Config-APIs

These APIs are required, if we wish to control certain configurations from the InstaMsg-Server.    
Following methods need to be implemented in **device/testDevice/instamsg/DeviceConfig.java**, for the configurations to be "editable from server"

`public void initConfig()`    
`public String getConfigValueFromPersistentStorage(String key)`      
`public ReturnCode saveConfigValueOnPersistentStorage(String key, String json)`     
`public ReturnCode deleteConfigValueFromPersistentStorage(String key)`    

Please refer **device/linux/instamsg/DeviceConfig.java** for example-implementations.

#User-APIs

* [Messaging-APIs](https://github.com/InstaMsg/instamsg-java/blob/master/common/instamsg/driver/MessagingAPIs.java)  

* [Log-APIs](https://github.com/InstaMsg/instamsg-java/blob/master/common/instamsg/driver/LogAPIs.java)   

* [Config-APIs](https://github.com/InstaMsg/instamsg-java/blob/master/common/instamsg/driver/ConfigAPIs.java)  
Please note for this to work, the [kernel-config-APIs](https://github.com/InstaMsg/instamsg-java/wiki#config-apis) must be implemented first (just one-time-process, as with every other InstaMsg-Kernel-API).


#Writing new-application

With the InstaMsg-Kernel APIs implemented as part of the above publisher/subscriber binary, new application can be simply written by calling the following method ::

`public static void start(InitialCallbacks callbacks, int businessLogicInterval)`   

where **callbacks** is an implementation of **common/instamsg/driver/InitialCallbacks.java**.
The details of this callbacks-APIs are detailed at ::

* [Callbacks-Explanation-1](https://github.com/InstaMsg/instamsg-java/blob/master/common/instamsg/driver/OneToOneHandler.java) 
* [Callbacks-Explanation-2 (extension of previous callback)](https://github.com/InstaMsg/instamsg-java/blob/master/common/instamsg/driver/InitialCallbacks.java)
* [POJO (as a book-keeper required for One-To-One communication)](https://github.com/InstaMsg/instamsg-java/blob/master/common/instamsg/driver/OneToOneResult.java#L24)

Kindly view following sample applications bundled with InstaMsg.
In particular, these applications work best in pairs ::

* [Publisher](https://github.com/InstaMsg/instamsg-java/blob/master/common/apps/publisher/Main.java) and [Subscriber](https://github.com/InstaMsg/instamsg-java/blob/master/common/apps/subscriber/Main.java)
* [One-To-One Initiator](https://github.com/InstaMsg/instamsg-java/blob/master/common/apps/oneToOneInitiator/Main.java) and [Listener](https://github.com/InstaMsg/instamsg-java/blob/master/common/apps/subscriber/Main.java)


