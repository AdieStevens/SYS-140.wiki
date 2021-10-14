Memory Management: 
Using Partition, segmentation, and virtual memory, allows our computers to keep track of free and allocated memory locations, and to make memory available to new process 
Memory Partition is meant so you can multitask or multiprogramming, this is when you split the memory into different sections 
Virtual memory is a technique that give programs the impression of contiguous physical memory 
Paging is when the memory is split up into equal frames, the page frame and page are the same exact size so it can fit any page frame that it is assigned to 
Segmentation 
This is a more common way to protect your memory 
It’s an operating system that identifies an offset in a segment, basically it provides protection to memory that is in danger or could be lost/stolen 
 
Process Management:  
CPU executes programs and in these programs are processes such as a job and a time shared program 
Process needs resources from CPU to do its tasks, CPU then  gives these resources 
The process is the execution of certain task and multiple process can be done at the same time 
Operating system is in charge of these processes and gives them the tools needed 
OS creates these processes needed and destroys them if not needed 
Process can be at 5 states, currently running, waiting for CPU in order to run, waiting for input or output in order to be displayed, the OS did not place the process in queue and is suspended, last is the process is ready to go waiting for the CPU 
Implementation of Process: Keeps track of all processes??? 
Thread is a continuous flow of processes 
It is more efficient altogether, the OS is always having something done, and the programmer can know what is happening 
Process Scheduling: 
OS function 
?????? 
 
 
Selected Sections of Chapter 6 in A+ Textbook: 
Memory Overview  
SUMMARY: The software to make our computers operate is inside of the memory. There are two main types of memory, the first type is ROM (Read only memory) ROM data cannot be changed, when the power is removed ROM data stays. The second type and more complicated is RAM (Random Access Memory) Unlike ROM, RAM data goes away when the power is removed. RAM is split up into two different types of memory, first is DRAM (dynamic ram), it is the more common of the two, it is cheaper, however, it is slower than SRAM. Refreshing is the main reason why these chips are slower. The 1s and 0s inside these chips need to be refreshed, then over a certain amount of time information inside of DRAM is leaked out, the information that is stored in 1s and 0s must be rewritten, this is all called the refresh process. The second type is SRAM (Statistical RAM) ; this is not as common as DRAM, however, it can be found in multiple places, processor, motherboard and processor housing. The SRAM also called cache memory holds the most active data so that when you want to get this data it doesn't take as long as if you were to access it from the DRAM. However, it is important to keep in mind that RAM does not run everything, it is all a team, RAM, Hard Drive Space and video memory. 
 
Memory Module Types 
In table 6.1 you will see different types of memory modules 
The chipset is what determines if the motherboard can handle the faster memory 
Chipsets are important because they contain the communication between, local bus, memory, DMA interrupts, and cache memory. 
It is important to refer to the motherboard documentation to see what is compatible or not, because motherboards are very specific on what features the memory chips can have. 
Memory chips also have a heat spreader case around them, it's the thing that looks like metal covering the memory chip, this is to extract the heat away from the memory 
It is hard to tell the difference between DDR, DDR2, DDR3, DDR4, because they look exactly the same when you are holding them, even though each are very different 
Table 6.2 has the certain features on different types of DDR to show what they are capable of  
 
Memory features 
If you want to get a new memory chip you have to know all its features so therefore, first you know what it is capable of doing, and second most importantly you have to know if its compatible with your motherboard 
Table 6.3 goes into more detail about what features a memory chip might have and then the purpose of them  
For example a parity is a feature that checks data accuracy 
Make sure you research what your motherboard can take as some can take non parity and ECC others only one of the two, this is important so you don't waste time or money on a memory chip 
Trade magazines and of course the internet are the best ways to stay updated on newly update memory chips 
A memory chip could also use more than just one of the categories from the tables above 
Tip: If you are buying a memory chip and it DOES NOT mention error correction the chip is non parity 
 
Windows Disk Caching 
   Virtual memory is if you were using RAM but instead using hard drive space, you use this to multitask programs and for larger applications 
Tip: It would be best to place your swap file on the fattest drive with the most amount of space 
Paging file like I talked about earlier is a certain amount of hard drive space that you would use to act as if were RAM, the more space you have the better this will work, this is commonly also known as swap file 
In different windows there are different commands to adjust virtual memory size, I operate in windows 10 so this is how I would do it; go to your settings search button, type performance, click adjust the appearance and performance of windows link, click advance tab then change button, change the parameters then click the ok button twice  
Let's say you have a 32 bit windows operating system, this would be 4GB of address space. These 4 Gb get split into two different sections, one shared with everything the other 2 GB is reserved for a certain application. Then this is divided into different pages, then our computer transfers as much RAM as it can to a certain application, finally our operating system swaps the application to and from the file as needed. This is the Paging file process. 
Monitoring Memory Usage in Windows 
Performance Utility in task manager is used to monitor memory usage 
To access simply type ‘Task Manager’ in windows key 
In table 6.8 it shows windows 7 performance fields and there description so you know what they do, however, im windows 10 so this does not apply to me  
Windows 8/10 have a different view of it than if you were on windows 7, however, you would still get to it the same way. Task manager-Performance 
In order to see your memory data you will have to click on the memory tab to the left, then it will move to a big screen showing you the activity 
Then on the bottom it will show in more details of how much memory you are using and how much free memory space you have   
Then under that in figure 6.9 it shows the performance tab fields, this is each of the fields in memory and what they do. For example, Paged Pool: “Memory set aside for operating system functions or device drivers that could be written to disk if necessary” 
Flash Memory 
  Flash memory is important because its the memory that holds the data even when power is turned off
Flash memory does not have to be refreshed like DRAM or need power like SRAM 
Flash memory can be in a form of a USB flash drive or cards 
Flash drive failure usually occurs when the flash drive is unsafely removed 
To have this not happen you have to double click the remove hardware icon, then safely remove hardware and eject media 
Flash drives are great for storage, as they are super easy to use, and very cost efficient for how much space you can get out of them 
Have you ever had issues with a program using excessive amounts of memory or disk space and slowing down your computer? If so, how did you identify and solve the problem? 
Yes I have. I am a big gamer and when the new Modern Warfare Warzone came out I had to get it, I noticed I would crash pretty often, not because of internet failure, but because I didn’t have the storage to play. So I hit my windows key and searched up  storage settings, it was completely full with maybe 2-5 gb left of storage. So sadly, I had to delete some games that weren't that important to be anymore as they used to be, when I uninstalled the games I had plenty of storage to play without any problems. It was a very simple fix, however, very sad. 
Talk about your experience with using flash memory (for example, USB flash drives) in the past. Do you think making hard drives out of flash memory rather than spinning disks would be a good decision? (We'll be discussing drives like this in more detail in a couple of weeks!) 
	I only have experience with USB flash drives, very little, I believe when I was younger I saved a minecraft world onto a flash drive as I was wiping my PC and that's what the internet told me to do, other than that I looked up the performances on each and this is what I found;  Although hard drives can hold more space, flash drives use up to 50 percent less power and are a lot faster read/writers than spinning disk. Flash drives can go up to speeds such as 500 MB/s whereas spinning disk only 120. So in my personal opinion I think it would be better to make hard drives out of flash memory rather than spinning disks. 
 
Source: 
“HDD vs Flash - the Differences between Flash and HDD.” Nexstor, 19 Sept. 2018, nexstor.com/hdd-vs-flash/.
