---
title: Named Pipe or FIFO
---
Pipe 

It is "|" we are usually using with commands such as find, ls, etc. It's workflow is simply one direction meaning that it is working as long as the process that runs that command is running. It is also called unnamed pipe. 

![](/assets/images/named-pipe-explained.png)

![](/assets/images/named-pipe-explained.png)

For example, ls /etc | grep ssh --&gt; for this command, pipe stores the results of ls /etc in an invisible buffer and extracts "ssh" as per the second part of the command.

On the other hand, Named Pipe is a file with a name that can temporarily store text and other things.