Welcome to the Chat-Application-using-Shared-Memory wiki!

# ABSTRACT
The GUI Based Chat application designed in this project makes use of the concept of shared memory in the operating system. Typically, this project can be considered as a replica of a modern chat application but designed in low-level languages. The extensive use of C programming language and the concept of shared memory is what makes this project statement look like.
The purpose of this project is to demonstrate how processes communicate with one another with the use of OS characteristics know as Shared Memory. In computer science, shared memory is a memory that may be simultaneously accessed by multiple programs with the intent to provide communication among them or avoid redundant copies. Shared memory is an efficient means of passing data between programs.
We have implemented Interprocess communication using shared memory. Inter-Process Communication through shared memory is a concept where two or more process can access the common memory. And communication is done via this shared memory where changes made by one process can be viewed by another process.
These are some of the main concepts used in the following project to retrieve the final output.


***

# INTRODUCTION

1. Introduction

***
The problem with pipes, FIFO, and message queue – is that for two processes to exchange information. The information has to go through the kernel.

•	Server reads from the input file.

•	The server writes this data in a message using either a pipe, FIFO, or message queue.

•	The client reads the data from the IPC channel, again requiring the data to be copied from kernel’s IPC buffer to the client’s buffer.

•	Finally the data is copied from the client’s buffer.

A total of four copies of data are required (2 reads and 2 writes). So, shared memory provides away by letting two or more processes share a memory segment. With Shared Memory the data is only copied twice – from the input file into shared memory and from shared memory to the output file.

![](https://www.tutorialspoint.com/inter_process_communication/images/shared_memory.jpg)

Figure: - Shared Memory


***
2. System Calls Used

***

The following system calls are used during the implementation of shared memory:

 	int shmget(key_t key, size_t size, int shmflg)

The above system call creates or allocates a System a shared memory segment. The arguments that need to be passed are as follows –
The first argument, key, recognizes the shared memory segment. The key can be either an arbitrary value or one that can be derived from the library function ftok().

The second argument, size, is the size of the shared memory segment rounded to multiple of PAGE_SIZE.
The third argument, shmflg, specifies the required shared memory flag/s such as IPC_CREAT (creating new segment) or IPC_EXCL 
This call would return a valid shared memory identifier (used for further calls of shared memory) on success and -1 in case of failure. To know the cause of failure, check with errno variable or perror() function.

 	void * shmat (int shmid , const void *shmaddr, int shmflg)
The above system call performs shared memory operation for System shared memory segment i.e., attaching a shared memory segment to the address space of the calling process. The arguments that need to be passed are as follows –

The first argument, shmid, is the identifier of the shared memory segment. This id is the shared memory identifier, which is the return value of shmget() system call.
The second argument, shmaddr, is to specify the attaching address. If shmaddr is NULL, the system by default chooses the suitable address to attach the segment. If shmaddr is not NULL and SHM_RND is specified in shmflg, the attach is equal to the address of the nearest multiple of SHMLBA (Lower Boundary Address).
The third argument, shmflg, specifies the required shared memory flag/s such as SHM_RND (rounding off address to SHMLBA) or SHM_EXEC (allows the contents of the segment to be executed) or SHM_RDONLY (attaches the segment for read-only purpose, by default it is read-write) or SHM_REMAP (replaces the existing mapping in the range specified by shmaddr and continuing till the end of the segment).

This call would return the address of the attached shared memory segment on success and -1 in case of failure. To know the cause of failure, check with errno variable or perror() function.

 	int shmdt (const void *shmaddr)
The above system call performs shared memory operation for System V shared memory segment of detaching the shared memory segment from the address space of the calling process. The argument that needs to be passed is −
The argument, shmaddr, is the address of the shared memory segment to be detached. The to-be-detached segment must be the address returned by the shmat() system call.
This call would return 0 on success and -1 in case of failure. To know the cause of failure, check with errno variable or perror() function.

 	int shmctl(int shmid, int cmd, struct shmid_ds *buf)
The above system call performs a control operation for a System shared memory segment. The following arguments need to be passed −
The first argument, shmid, is the identifier of the shared memory segment. This id is the shared memory identifier, which is the return value of shmget() system call.
The second argument, cmd, is the command to perform the required control operation on the shared memory segment.
The third argument, buf, is a pointer to the shared memory structure named struct shmid_ds. The values of this structure would be used for either set or get as per cmd.


***

# DESIGN

The project was implemented on Ubuntu OS using Virtual Machine. To run this project, the following is the process to execute in order to produce a proper output. The following figure shows a screenshot of the terminals in which the project is executed using the CLI (Command Line Interface). 
![](https://github.com/SAKET-SK/Chat-Application-using-Shared-Memory/blob/main/OS%20Project/os%20ss.png)
Figure: - Working of the project in CLI mode. GUI will be added in further developments of this same project.

***

# FEATURES

* 	Built using the basic C programming language with the help of Linux Distribution incorporating 1-1 communication.

* 	Fast Message Transfer.

* 	Easy to interact with the system.

* 	Compatible in all of the Linux distributions like Fedora, UNIX, etc.

***

# FUTURE IMPROVEMENT OF PROJECT 

* 	As mentioned in the topic, we have not added GUI in the project. The GUI will be added in further improvements.

* 	Currently the system can handle only 1 to 1 communication. We will add multi-user communication in further updates.


* 	The project does not give a proper output when we try to perform multiple terminals in order to perform multi-user communication. We will try to rectify the problem in a future update.

***

# CONCLUSION

The report has discussed the development of a GUI Based Chat Application project (GUI to be added later). The main objective was to implement the concept of Shared Memory in the project in order to grasp its concept more clearly by the students. Also, another concept of Inter-Process communication was also used. Both of the objectives were met to the final as we, the students, understood the topic more thoroughly. By using the concept of Shared Memory, the application was able to perform as it was expected. The only thing we encountered in this project was GUI which we will be using the gtk library for implementing the GUI in the same project in later stages of development.

The lab introduced us to the concept of an operating system and many other important concepts to be learned in the subject. In the lab, we learned and implemented many Operating System concepts which are necessary to be learned by every student in their tenure as a learner in their respective colleges. Besides the concept of the Shared Memory, it has many other applications in real life such as eXtremeDB allows two or more processes in a multi-processing operating environment (for example, Linux and Windows platforms) to share a common database. 

Thus we have clearly understood what we have implemented and also know the working of the application where we can understand the flow of the project and develop it further in near future time to come by.


***

# REFERENCES

1)	https://www.gtk.org/docs/
2)	Shared Memory Guide online :- https://docs.oracle.com/cd/E19455-01/806-4750/chap7rt-67/index.html
3)	For detailed explanation of Shared Memory Concept :https://fastdds.docs.eprosima.com/en/latest/fastdds/transport/shared_memory/shared_memory.html
4)	Inter-process Communication Guide :- https://opensource.com/article/19/4/interprocess-communication-linux-storage
5)	https://www.youtube.com/playlist?list=PLaybP4QvyRH1obigtMQwhB2DWhPKg32_T




