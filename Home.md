
***
# Purpose

This page lists down the steps to port an existing InstaMsg-application on a new device.   
In particular, this page lists down the steps to port following two apps ::

* **publisher**, which publishes MQTT-messages on a topic.
* **subscriber**, which subscribes on the same topic, and receives the messages whenever **publisher** publishes MQTT-messages on that topic.

During the process of porting the above, the InstaMsg-Kernel would be prepared.
Thereafter, the same InstaMsg-Kernel code would be usable by any app. 

In other words, after we have successfully completed the above "Hello World" device-communication-scenario, none of the other apps need to worry about implementing the device-specific InstaMsg-Kernel code.

In general, if we wish to build a binary for application titled **app** for a device titled **device**, simple following command needs to be run

`./build_binary.sh app device`

There is a many-to-many correspondence between **app** and **device**.
That is,

* An **app** once written can be made to run on any **device**.
* Once the **device** specific InstaMsg-Kernel code is written, it can run any business-logic of any **app**

So, in the process of porting our "Hello World", we are completing the **device** part (for the device in hand) of the apps-devices ecosystem.

# Overview of the code-architecture

Every application-code is divided into two categories ::

* **Common** code, which is completely device-agnostic.     
    The device-implementors must not worry of this section.

* **Device-Specific** code, which needs to be implemented per-device.      
    This code is primarily concerned with the following interface-implementations      
    * **Socket/Network/Connectivity functionality**, that allows the device to connect to the Internet.       
    * **Logging functiality**, that helps us track what the binary is doing :)     
    * **Timing functionality** (mainly providing a minimal delay-method)

    As is obvious, above functionalities are very device-specific, and thus (obviously) there can be no one code for the above interfaces that runs on all devices.

    For example, some devices might have a SIM-card-based-GPRS-interface to connect to Internet, while some might have a vanilla wifi-module embedded on the SOC.    

    Some devices might possess a full-fledged file-system built-in, while some might only possess the luxury of a UART-based-serial-logger.     

    Nearly every device (at least in the embedded-world) has its own unique way to provide timing-functionalities.

So, all in all, in the process of porting, we will be concerned in implementing the **Device-Specific** code for the device in hand.  
 
Ultimately, a single-binary would be built, by compiling-and-linking the code of both the **Common** and **Device-Specific** sections together.


### Important things to know

* **Common** code is **100% bare-metal C**.

 This means that this section of code is compilable on any device with a bare-metal-C compiler, and does not require any fancy OS-libraries.

 This inherently means that above code is compilable on ***any*** C-compiler (since every C-compiler, however small or advanced, has to support bare-metal-C rules).

* **Common** code is **100% Single-Threaded Code**. 

 This is in keeping with the mantra of sticking to bare-metal-C (because multi-threading libraries are very device-specific, with some devices not having the luxury of multi-threading at all).

* **Device-Specific** code-implementors are free to choose whatever libraries they desire.

 The only thing that should be remembered is that the entry- and exit-points of every device-specific code-method must be wrapped in a pseudo-synchronous context. 

 For example, a device might choose to implement a method *get_modem_serial_number* through a AT-command which responds in an (asynchronous) interrupt-driven manner. This is fine, as long as the **Common** driver/callee code receives the result of *get_modem_serial_number* in a pseudo-synchronous manner.

# Steps

##1)
Clone the repository

`git clone git@github.com:InstaMsg/instamsg-c.git`  
`cd instamsg-c`

##2)
Create a folder for the new-device, in which the **Device-Specific** code will be implemented.  

`cp -r device/stub/ device/test_device`

##3)  
Open the file

`vim device/test_device/instamsg/Makefile`  

and change the following to the compiler that is to be used for compiling-code for this device.

`# Compile-cum-Link command for the platform.`  
`#`  
`# Please note that compilation-and-linking is done all in one step`  
`# (and not in two separate "compile" and "link" steps).`  
`#`  
`COMPILE_COMMAND="gcc "`  

Also, if the device is an embedded-device, the code would also need to be flashed on the device. That can be done by specifying the extra commands via the following section ::

`# Any final commands that need to be run.`  
`#`  
`# Most-likely, these commands would (prepare to) flash the`  
`# binaries on the end-device.`  
`#`  
`# For this, these commands would need to require the location`  
`# of the output-directory of "instamsg" binary.`  
`#`  
`# Whenever this is required, use OUT_DIR (without any dollar`  
`# sign or anything), and the main builder-script will take`  
`# care of that.`  
`#`  
`# For example,`  
`#`  
`#             device_flashing_binary OUT_DIR/instamsg /dev/devID`  
`#`  
`#declare -a FINAL_COMMANDS=("command-1" "command-2" "and" "so" "on") `  

##4)
Choose the implementation of "sg_sprintf", by defining the proper value in **device/test_device/instamsg/device_defines.h**

The default implementation (built-in into InstaMsg) can be seen in **device/stub/instamsg/device_defines.h**. A device-specific implementation-reference has been defined **device/linux_desktop/instamsg/device_defines.h**

##5)  
Next, run the following two commands, which compile the "publisher" and "subscriber" binaries for test_device.  

Both these commands must run successfully without any errors. If not, the file **device/test_device/instamsg/Makefile** needs to be re-examined and modified accordingly.  

***Please do not move forward, unless the commands run to perfection. There is no point moving forward if this step is not passed successfully***.

`./build_binary.sh publisher test_device`  
`./build_binary.sh subscriber test_device`

##6)  
Now, that the binaries are compiled, we must run them.
But before that, we need a "logger", by which we can track what the binary is doing.

(Unfortunately), this section is in **Device-Specific** section, and the device will have to implement the logging interface.

Two options exist ::

####File-System-Based Logger

If device chooses to use this, then the device must do the following three sub-steps ::

a)   
Implement (at a minimum) the following three methods in **device/test_device/instamsg/device_file_system.c**

* `void connect_underlying_file_system_medium_guaranteed(FileSystem* fs)`  
* `int file_system_write(FileSystem *fs, unsigned char* buffer, int len)` 
* `void release_underlying_file_system_medium_guaranteed(FileSystem* fs)` 

Please refer **device/linux_desktop/instamsg/device_file_system.c** and **device/linux_desktop/instamsg/device_file_system.h** for implementation-example of the above 3 methods.

b)  
Uncomment the following in **device/test_device/instamsg/Makefile**

`# Uncomment the following, if device provides File-System-Implementation.`  
`#`  
`#FS_COMMUNICATION_IMPL="Y"`

c)  
From now on, remember that **/home/sensegrow/instamsg.log** is the log-file :)


####Serial Logger

If device chooses to use this, then the device must implement the following three methods in **device/test_device/instamsg/device_serial_logger.c**

* `void init_serial_logger()`  
* `int serial_logger_write(unsigned char* buffer, int len)`  
* `void release_serial_logger()` 

##7)
Also, the following methods need to be implemented in **device/test_device/instamsg/device_time.c**, else the binaries will crash due to not-available timer-functions.

* `void init_global_timer()`  
* `unsigned long getMinimumDelayPossibleInMicroSeconds()`  
* `void minimumDelay()`  
* `unsigned long getCurrentTick()`

Please refer **device/linux_desktop/instamsg/device_time.c** for example-implementations.

##8)
Lastly, implement the following method in **device/test_device/instamsg/device_misc.c**

`void get_device_uuid(char *buffer, int maxbufferlength)`  

**The above method must fill in a truly-universally-unique-value for each device in "buffer".**

Let's say, above method provides the following values for our two instances of test_device ::

* Instance-1 ==> TEST-DEVICE:UUID:Key-1
* Instance-2 ==> TEST-DEVICE:UUID:Key-2

##9)

Provision the above two devices, using the corresponding value returned from step-7 as the **provisioning-id**. Please refer the following link for provisioning-details ::

[Provisioning Device On InstaMsg-Server](https://docs.google.com/document/d/1Xqg0x25X1Nn_TkuZ90ZCQuBAOq75qIvZyntXyqz1JaA/edit?usp=sharing)

Please remember to specifiy the following, while provisioning the client-devices ::

* Instance-1 (provisioning-id = *TEST-DEVICE:UUID:Key-1*) must have *listener_topic* as one of the Sub-topics.
* Instance-2 (provisioning-id = *TEST-DEVICE:UUID:Key-2*) must have *listener_topic* as one of the Pub-topics.

Let's say, after provisioning, following client-ids are returned ::

* Instance-1 ==> d0f52040-a890-11e4-bf6e-404014d5dd81
* Instance-2 ==> 2ebb9430-aa9d-11e4-a4c6-404014d5dd81

##10)
Re-compile the binaries, as per step 4).


##11)
Now with logger- and timer-interfaces implemented, run the "subscriber" binary as ::

`./build/subscriber/test_device/instamsg`  

It gives failure logs as below ::

`Device-UUID :: [TEST-DEVICE:UUID:Key-1]`  
`Socket not available at physical layer .. so nothing can be read from socket.`  
`COMPLETE [TCP-SOCKET] STRUCTURE, INCLUDING THE UNDERLYING MEDIUM CLEANED FOR HOST = [platform.instamsg.io], PORT = [1883].`  
`Device-UUID :: [TEST-DEVICE:UUID:Key-1]`  
`Socket not available at physical layer .. so nothing can be read from socket.`  
`COMPLETE [TCP-SOCKET] STRUCTURE, INCLUDING THE UNDERLYING MEDIUM CLEANED FOR HOST = [platform.instamsg.io], PORT = [1883].`  
`Device-UUID :: [TEST-DEVICE:UUID:Key-1]`  
`Socket not available at physical layer .. so nothing can be read from socket.`  
`COMPLETE [TCP-SOCKET] STRUCTURE, INCLUDING THE UNDERLYING MEDIUM CLEANED FOR HOST = [platform.instamsg.io], PORT = [1883].`  
`Device-UUID :: [TEST-DEVICE:UUID:Key-1]`  
`Socket not available at physical layer .. so nothing can be read from socket.`  
`COMPLETE [TCP-SOCKET] STRUCTURE, INCLUDING THE UNDERLYING MEDIUM CLEANED FOR HOST = [platform.instamsg.io], PORT = [1883].`  
`Device-UUID :: [TEST-DEVICE:UUID:Key-1]`  
`Socket not available at physical layer .. so nothing can be read from socket.`  
`COMPLETE [TCP-SOCKET] STRUCTURE, INCLUDING THE UNDERLYING MEDIUM CLEANED FOR HOST = [platform.instamsg.io], PORT = [1883].`  
`Device-UUID :: [TEST-DEVICE:UUID:Key-1]`  
`Socket not available at physical layer .. so nothing can be read from socket.`  
`COMPLETE [TCP-SOCKET] STRUCTURE, INCLUDING THE UNDERLYING MEDIUM CLEANED FOR HOST = [platform.instamsg.io], PORT = [1883].`


##12)
Kill the "subscriber" binary, and similarly  run the "publisher" binary, as

`./build/publisher/test_device/instamsg`

Following logs are obtained ::

`Device-UUID :: [TEST-DEVICE:UUID:Key-2]`     
`Socket not available at physical layer .. so nothing can be read from socket.`      
`Publishing message [Test 1] to topic [listener_topic]`      
`Socket not available at physical layer .. so packet cannot be sent to server.`     
`Publishing failed, error-code = [-1]`       

`COMPLETE [TCP-SOCKET] STRUCTURE, INCLUDING THE UNDERLYING MEDIUM CLEANED FOR HOST = [platform.instamsg.io], PORT = [1883].`      
`Device-UUID :: [TEST-DEVICE:UUID:Key-2]`      
`Socket not available at physical layer .. so nothing can be read from socket.`     
`No result obtained for msgId [1] in the specified period`     

`Publishing message [Test 2] to topic [listener_topic]`     
`Socket not available at physical layer .. so packet cannot be sent to server.`    
`Publishing failed, error-code = [-1]`    

`COMPLETE [TCP-SOCKET] STRUCTURE, INCLUDING THE UNDERLYING MEDIUM CLEANED FOR HOST = [platform.instamsg.io], PORT = [1883].`   
`Device-UUID :: [ATOLL:IMEI:353173063467219]`    
`Socket not available at physical layer .. so nothing can be read from socket.`   
`No result obtained for msgId [2] in the specified period`   

`Publishing message [Test 3] to topic [listener_topic]`       
`Socket not available at physical layer .. so packet cannot be sent to server.`    
`Publishing failed, error-code = [-1]`    

`COMPLETE [TCP-SOCKET] STRUCTURE, INCLUDING THE UNDERLYING MEDIUM CLEANED FOR HOST = [platform.instamsg.io], PORT = [1883].`      
`Device-UUID :: [TEST-DEVICE:UUID:Key-2]`        
`Socket not available at physical layer .. so nothing can be read from socket.`    
`No result obtained for msgId [3] in the specified period`    



##13)
As is evident in steps 10) and 11), there is no connectivity, hence none of the binaries are able to connect to InstaMsg-Server. So, we would need to implement the following methods in **device/test_device/instamsg/device_socket.c**

* `void connect_underlying_socket_medium_try_once(Socket* socket)`  
* `int socket_read(Socket* socket, unsigned char* buffer, int len, unsigned char guaranteed)`  
* `int socket_write(Socket* socket, unsigned char* buffer, int len)`    
* `void release_underlying_socket_medium_guaranteed(Socket* socket)`  

Please refer **device/linux_desktop/instamsg/device_socket.h** and **device/linux_desktop/instamsg/device_socket.c** for example-implementations.

#14)
If the implementation in 12) is secure, uncomment the following in **device/test_device/instamsg/Makefile**

`# Uncomment the following, if the socket-implementation provided `  
`# by the device is secured.`  
`#`  
`#IS_SSL="Y"`

##15) (Only applicable for GSM-devices)

For GSM devices, additional following things need to be done ::

Implement the following method in **device/test_device/instamsg/device_socket.c**

`void get_latest_sms_containing_substring(Socket *socket, char *buffer, const char *substring)`

Uncomment the following in **device/test_device/instamsg/Makefile**

`# Uncomment the following, if device is a GSM-device.`  
`# Uncommenting this, causes the device to wait for a SMS`  
`# from the InstaMsg-server, containing the following params ::`  
`#`  
`#       APN`  
`#       APN-Username`  
`#       APN-Password`  
`#`  
`# Above parameters are required to make a connection to the Mobile-APN.`  
`#`  
`#IS_GSM_DEVICE="Y"`

##16)
Re-compile the binaries, as per step 4).

##17)
On **first** instance of the particular test_device, run the **subscriber** binary as ::

`./build/subscriber/test_device/instamsg`

and the following logs are observed in the log-interface of this first-instance ::

`TCP-SOCKET UNDERLYING_MEDIUM INITIATED FOR HOST = [platform.instamsg.io], PORT = [1883].`  
`Device-UUID :: [TEST-DEVICE:UUID:Key-1]`  
`Connected successfully to InstaMsg-Server.`   
`Not publishing empty-message to topic [instamsg/client/session]`   
`Not publishing empty-message to topic [instamsg/client/metadata]`   
`Not publishing empty-message to topic [instamsg/client/signalinfo]`    
`Subscribing to topic [listener_topic]`    
`Subscribed successfully.`  

`Received client-id from server via PROVACK [d0f52040-a890-11e4-bf6e-404014d5dd81]`  


`The special-topics value :: `  


`FILES_TOPIC = [instamsg/clients/d0f52040-a890-11e4-bf6e-404014d5dd81/files],`  
`REBOOT_TOPIC = [instamsg/clients/d0f52040-a890-11e4-bf6e-404014d5dd81/reboot],`  
`ENABLE_SERVER_LOGGING_TOPIC = [instamsg/clients/d0f52040-a890-11e4-bf6e-404014d5dd81/enableServerLogging],`  
`SERVER_LOGS_TOPIC = [instamsg/clients/d0f52040-a890-11e4-bf6e-404014d5dd81/logs],`  
`FILE_UPLOAD_URL = [/api/beta/clients/d0f52040-a890-11e4-bf6e-404014d5dd81/files]`

`SUBACK received for msg-id [1]`  

**As is seen, the "subscriber" binary has successfully subscribed to "listener_topic" (confirmed by receipt of SUBACK), and will receive messages whenever someone publishes messages on this "listener_topic".**


##18)
On **second** instance of the particular test_device, run the **publisher** binary as ::

`./build/publisher/test_device/instamsg`

and the following logs are observed in the log-interface of this second-instance ::
  
`TCP-SOCKET UNDERLYING_MEDIUM INITIATED FOR HOST = [platform.instamsg.io], PORT = [1883].`   
`Device-UUID :: [TEST-DEVICE:UUID:Key-2]`   
`Connected successfully to InstaMsg-Server.`   
`Not publishing empty-message to topic [instamsg/client/session]`   
`Not publishing empty-message to topic [instamsg/client/metadata]`   
`Not publishing empty-message to topic [instamsg/client/signalinfo]`   
`Received client-id from server via PROVACK [2ebb9430-aa9d-11e4-a4c6-404014d5dd81]`  


`The special-topics value :: `  


`FILES_TOPIC = [instamsg/clients/2ebb9430-aa9d-11e4-a4c6-404014d5dd81/files],`  
`REBOOT_TOPIC = [instamsg/clients/2ebb9430-aa9d-11e4-a4c6-404014d5dd81/reboot],`  
`ENABLE_SERVER_LOGGING_TOPIC = [instamsg/clients/2ebb9430-aa9d-11e4-a4c6-404014d5dd81/enableServerLogging],`  
`SERVER_LOGS_TOPIC = [instamsg/clients/2ebb9430-aa9d-11e4-a4c6-404014d5dd81/logs],`  
`FILE_UPLOAD_URL = [/api/beta/clients/2ebb9430-aa9d-11e4-a4c6-404014d5dd81/files]`  

`Publishing message [Test 1] to topic [listener_topic]`  
`Published successfully.`  

`PUBACK received for msg-id [4]`  
`PUBCOMP received for msg-id [4]`  
`Publishing message [Test 2] to topic [listener_topic]`  
`Published successfully.`  

`PUBACK received for msg-id [5]`  
`PUBCOMP received for msg-id [5]`  
`Publishing message [Test 3] to topic [listener_topic]`  
`Published successfully.`  

`PUBACK received for msg-id [6]`  
`PUBCOMP received for msg-id [6]`  
`Publishing message [Test 4] to topic [listener_topic]`  
`Published successfully.`  

`PUBACK received for msg-id [7]`  
`PUBCOMP received for msg-id [7]`  
`Publishing message [Test 5] to topic [listener_topic]`  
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

We have successfully deployed binaries (**publisher** on Instance-1 of test_device, and **subscriber** on Instance-2 of test_device), by simply implementing the following interfaces

* Logging-Interface
* Timing-Interface
* UUID-generator-Interface
* Networking-Interface

#Optional-Kernel-APIs

### Config-APIs

These APIs are required, if we wish to control certain configurations from the InstaMsg-Server.    
Following methods need to be implemented in **device/test_device/instamsg/device_config.c**, for the configurations to be "editable from server"

`void init_config()`    
`int get_config_value_from_persistent_storage(const char *key, char *buffer, int maxBufferLength)`      
`int save_config_value_on_persistent_storage(const char *key, const char *value)`     
`int delete_config_value_from_persistent_storage(const char *key)`    

Please refer **device/linux_desktop/instamsg/device_config.c** for example-implementations.

#User-APIs

* [Messaging-APIs](https://github.com/InstaMsg/instamsg-c/blob/master/common/instamsg/driver/include/instamsg.h#L126)  

* [Log-APIs](https://github.com/InstaMsg/instamsg-c/blob/master/common/instamsg/driver/include/log.h#L33)   

* [Config-APIs](https://github.com/InstaMsg/instamsg-c/blob/master/common/instamsg/driver/include/config.h#L29)  
Please note for this to work, the [kernel-config-APIs](https://github.com/InstaMsg/instamsg-c/wiki#config-apis) must be implemented first (just one-time-process, as with every other InstaMsg-Kernel-API).

