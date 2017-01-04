So, what’s up fellas! LUV’ing so far?. LUV has grown so much since we last discussed about it. In this article we will talk about one of the coolest features of LUV. Lets dive in!
 
Debugging is important specifically if you are working to resolve an issue, if you can’t move further with your testing  or your system doesn’t support any sort of testing. It can be really helpful if you can reproduce the same issue. Debugging can be done in many ways.


The serial console is a connection over the RS-232 or serial port connection that allows an user to access a computer/system console. Such console is accessed via multiple programs such as, [PUTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) and [PICOCOM](https://developer.ridgerun.com/wiki/index.php/Setting_up_Picocom_-_Ubuntu) etc.,  If an user faces an issue such as kernel panic that is displayed on the screen then serial console can be used to record that message. Using serial console requires another machine. Given that this is one of the simplest forms of debugging and is most reliable in cases specially where we don’t have access to the hardware debugger, the downside of serial console is that it will miss very early boot problems when the serial ports are still not enabled.
 
What if the machine is located else? And where do you still want to use this reliable way to record the messages? 
 
Well, one can try Telnet. Telnet is an application layer protocol that works over TCP/IP protocol for accessing remote computers. With Telnet, a user can access a computer that is located remotely. It works when an user installs a Telnet application in his/her computer and also on the computer that he/she wishes to telnet.

Or try Netconsole! Netconsole is a Linux feature and a kernel module that sends all kernel log messages to a remote machine over the network. It does not have all overwhelming userspace messages and pretty convenient when a serial console is unavailable. Netconsole (network console) is just an alternative to serial console and  is most useful when the system has no serial port as is the case with many systems in the field for instance laptops.
 
Of all the available options we choose to proceed with Netconsole as already stated, it comes in handy when no serial console is available and, importantly, it is a powerful kernel debugging tool. It sends the kernel log messages(dmesg)to a different machine over UDP packets and helps in kernel debugging when there is system hang.
 
LUV is used to test systems for any firmware issues and there is a possibility that the system may hang during the execution of LUV. It is very important that LUV gets the debug information to narrow down the causes and provide support to its users.

In order to make use of the netconsole feature in LUV ,users must be aware of its usage. Let’s discuss how it is used..
 
The current release of luv-netconsole could support Linux and Microsoft Windows hosts and remote machines. However, at the moment it is only possible to make changes in the luv.cfg file using a Linux system. This file is available in the second partition of the image mounted or flashed in a USB stick.
 
Choose the IP address and port number where you want all messages to be sent to. Once decided, you can replace the dummy IP address and port number given in luv.cfg(available in boot partition) as LUV_NETCONSOLE=10.11.12.13,64001 (the IP address and port number respectively).

screenshot 1

The luv.cfg file is located in boot partition. Edit the file to meet the needs of netconsole.

screenshot 2

Wondering how to get the ip address and port number? 
If you are on Linux machine , open a terminal and type

   `$ ifconfig`
 
Look for interfaces like eth0, eth1, lo and wlan0. All the ethernet
interfaces are eth0, eth1 .., and lo is the loopback interface
(system uses to communicate with itself), and wireless interfaces
are wlan0, wlan1 etc. There can be interfaces (usually named by user
while setting up) other than the ones mentioned here.
 
Now look for 'inet addr' in available interfaces other than lo. If
you want to use wireless network look in 'wlan' interfaces, or look in
ethernet 'eth' interfaces etc.
 
inet addr is the IP address we are looking for.
 
Choose port numbers which are not reserved for any kernel activities
like 4000's and above. port 64001 is chosen in luv-netconsole.
 If you are on Windows machine , open command prompt and type

>`ipconfig`

screenshot 3

 
look for the IPV4 Address ..

screenshot 4

On the remote machine, use netcat or nc to listen all the messages
that are being sent:
 
   `$ netcat -l -u <port number> (or)  nc -l -u <port number>`

example:

   `$ netcat -l -u 64001`

screenshot 5

screenshot 6

screenshot 7

screenshot 8

screenshot 9

In this way all the messages are available in a machine that you are listening and happy debugging!


