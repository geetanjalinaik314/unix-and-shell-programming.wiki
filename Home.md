# UNIX AND SHELL PROGRAMMING

## **SYNOPSIS:**
   
       dmesg [options]

       dmesg --clear
       dmesg --read-clear [options]
       dmesg --console-level level
       dmesg --console-on
       dmesg --console-off


## **DESCRIPTION :**
       dmesg is used to examine or control the kernel ring buffer.dmesg command also called as “driver message” or “display message” is used to examine the kernel ring buffer and print the message buffer of kernel. The output of this command contains the messages produced by the device drivers.

## **Usage of dmesg :**

When the computer boots up, there are lot of messages(log) generated during the system start-up.
So you can read all these messages by using dmesg command. The contents of kernel ring buffer are also stored in /var/log/dmesg file.

The dmesg command can be useful when system encounters any problem during its start-up, so by reading the contents of dmesg command you can actually find out where the problem occurred(as there are many steps in system boot-up sequence).

The default action is to display all messages from the kernel ring buffer.

***


## **OPTIONS:**

**-f: --facility list**
Restrict output to the given (comma-separated) list of facilities.  For example:

                     dmesg --facility=daemon
will print messages from system daemons only. 
![dmesg -f](https://github.com/geetanjalinaik314/unix-and-shell-programming/blob/master/dmesg%20f.PNG)
***
  
**-H: --human**
              Enable human-readable output.
![dmesg -H](https://github.com/geetanjalinaik314/unix-and-shell-programming/blob/master/of%20dmesg%20-H.PNG)


 ![Screenshot -H](https://github.com/geetanjalinaik314/unix-and-shell-programming/blob/master/geetha1.JPG)

***

****-k: --kernel  ****
Print kernel messages.
![dmesg -k](https://github.com/geetanjalinaik314/unix-and-shell-programming/blob/master/dmesg%20-k%20new.PNG)

 ![Screenshot -k](https://github.com/geetanjalinaik314/unix-and-shell-programming/blob/master/geetha2.JPG)

***
**-L: --color[=when]**
   
Colorize the output.  The optional argument when can be auto, never or always.  If the when argument is omitted, it defaults to auto.  The colors can be disabled
![screenshot of  dmesg-L](https://github.com/geetanjalinaik314/unix-and-shell-programming/blob/master/dmesg%20-L.PNG)

![Screenshot -L](https://github.com/geetanjalinaik314/unix-and-shell-programming/blob/master/geetha3.JPG)

***


**-l: --level list**
 
Restrict output to the given (comma-separated) list of levels. For example:

                     dmesg --level=err
![dmesg -l](https://github.com/geetanjalinaik314/unix-and-shell-programming/blob/master/dmesg%20l.PNG)