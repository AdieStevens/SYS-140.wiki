Storage Method Handout: 
??? I had a really hard time understanding this so I'll need to talk about this in class.


Secondary Storage Management Handout: 

Computer Systems are meant to run programs, when running a program you want that data to be in the main memory for running it. However, all data required to run all sorts of programs can not all reside in main memory as it is not enough storage and when power is turned off that data is usually lost Disks provide the most for secondary storage, the disks are split up into different parts all inside one, it starts with the platter is split up into multiple tracks then the tracks have multiple sectors, and every platter has two surfaces. All other features vary among what type of disk you buy and from whatever company you purchase it. The OS has standards for using their hardware efficiently and so do the disks, this is measured by disk bandwidth. The article then shows how to calculate access time. There are different types of disk space management, there is free space list which is just the free space you have after deleting something, bitmap is indicates whether a disk block is free for space or not using 1s and 0s, then linked list just points you in the direction of the next free block then so on. There are also Disk Space Allocation methods, as talked about earlier in the other handout. 


Storage Devices Overview  
Our storage devices in our computer is what holds all the data for all the things we save. Our data can be stored in different ways with different devices as seen in figure 7.1. A lot of people save their data through what we call the “cloud”, which is basically just hard drives, servers or different devices. This is through providers such as Google or microsoft. These give us a certain amount of free storage until it gets too full and you have to upgrade.
Hard Drive Overview 
Hard drives are ways we can store data, they can be in different locations, such as in our computer or outside of our computer connected through a USB port, for example, a hard drive can be found in an external enclosure that can be connected to the device through a USB. Nowadays hard drives can store tons of data going into the terabytes, however, are not as fast as lets say a flash drive, but a flash drive can’t hold as much data. Hard drives can be found in all different sizes. 
SSD Overview 
Solid State Drives 
Instead of using hard drive technology they use DRAM and nonvolatile flash memory 
SSDs are very useful as they dont use a lot of heat, are long lasting, fast, and much more. They fix the number 1 problem of hard drive failure. 
SSDs are DIFFERENT then hard drives in many different ways, one way is how the data is written, for example an SSD might have to take and move the data somewhere else then write the information to memory. 
To go into more depth if you wanted to erase and rewrite all memory blocks instead of just one you would use the wear leveling technique, the technologies used for this are software used to track usage and direct write the operations, other one, is having memory blocks stored for when one block fails, also technicians may use both of these technologies at the same time. 
SSD uses an algorithm where 0 bit shows that there is data there, and 1 bit there is no data, this retains that data even when the power is removed. Two types of technologies used inside the SSD are SLCs, and MLCs. 
SSD are a great piece of equipment however they are expensive
There are also SSHD which are still SSD they are just hybrid meaning those use both mechanical and flash technologies 
Hard Drive Interfaces Overview 
The hard drive has to follow certain rules to operate, the rules make up a standard called interface that looks over actions with the hard drive. 
Two hard drive interfaces 
Integrated Drive Electronics, these will mostly be found in your home or maybe your office computers. 
Small Computer System Interface, these are found in network servers 
There are also different interfaces that are attached through usb like we talked about earlier
IDE and SCSI both have the same concept of parallel transfer, meaning multiple devices can attach to the same bus, however, IDE can only support two, SCSI can support many more. 
Figure 7.12 demonstrates how this is done 
Nowadays it is more common to see serial architecture, which basically means sending one bit at a time over a single link.
Serial architecture is a point a to b bus where both sides have a single connection to the machine 
You can have more devices connect to a serial architecture because it scales configuration  easier. 
Serial transfer is shown in figure 7.14 
Hard Drive Preparation Overview (but ONLY look for the following definitions: cluster, sector, cylinder) 
Cluster: is the smallest amount of space reserved for one file and is made up of a specific number of sectors.
Sector: It is what tracks are separated into, normally each sector stores 512 bytes.  
Cylinder: A corresponding track on all surfaces of a hard drive. 


Fault Tolerance 
We gave fault tolerance that way after a hardware or software failure we can still have the ability to function 
This is enabled by using a drive array, which is the use of two or even more hard drives for speed and redundancy.  
This is also a RAID (redundant array of independent disk) 
Figure 7.39 shows how you would install this
A RAID made through windows is a Software RAID, this will allow you to control your RAID as well 
They can also be installed through flash cache modules 
There are different levels of RAID, some RAIDs can even be combined, however, the ones we usually see in Windows are level 0,1, and 5 as seen on table 7.7 
Figure 7.40 shows the RAID concepts 
RAID drives can be Hot Swapped meaning changed or installed while power is still on, however, it is important to read the drive and computer manual before doing this 
Many motherboards nowadays support RAID unlike before where you would have to buy an adapter 

Pick Two To Answer: 
Have you used cloud storage in the past? Do you prefer local or cloud storage of your data? Explain your answer. 
	I have been using cloud storage my whole life and the reason I like it better than local storage is that if I were to lose my device or was stolen I can still access that data by logging into my account rather than if it were in my local. Cloud storage is a lot more convenient and easier. 
Do you think adding more platters to a hard drive increases or decreases its mean time between failures (MBTF)?  
The more platters in a single hard drive means you can transfer more bytes within the time it was requested, so yes, I think adding more platters to a hard drive would increase the mean time between failures. 
