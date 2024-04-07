## Data transfer between levels:

* The information is stored in different memory levels. 

* Initially, the processor attempts to retrieve data from the quickest memory, a successful retrieval from memory is termed as a "hit."
* Failure to retrieve from the fastest memory results in a "miss." 

* Effective organization of memory is important to maximize the hit rates, aiming for hit rate of around 90%, 99%, or even 99.99%, depending on the memory hierarchy. 

![Untitled Diagram-Page-2 drawio](https://github.com/Soujanyasalonkar/FIFO2/assets/109354926/7d350882-4f5e-468d-98ae-99b1324c24b9)



* Ideally, the system operates smoothly with frequent hits, ensuring that data retrieval is efficient and well-organized. However, occasional misses prompt the system to move to the next memory level in search of the required information. 

* This approach involves attempting retrieval at each level successively; if unsuccessful, the system progresses to higher levels. Each transition between levels involves transferring a unit of data, known as a block. However, as the system progresses to higher levels due to misses, the unit of transfer may vary.

![Untitled Diagram drawio (2)](https://github.com/Soujanyasalonkar/FIFO2/assets/109354926/70921b92-8953-4a4c-81a7-afa6694484b6)

* For example, the communication between the processor and the data memory is in terms of block of data. The block of data is like a burst of AXI transfer and limited in size. 

* The data transfer between main memory and hard drive is in the form of pages. A page has bigger size compared to block data. We can call a page as a group of block data.





