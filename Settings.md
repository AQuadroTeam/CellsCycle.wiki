# Settings for config.txt

Field | Example | Description
----------------|------------------|-------------------------------------------------
LogFile | log.txt | The relative path of the file where the system writes log
Verbose | True | Specify if the system writes logs only on LogFile (False) or in console and LogFile (True)
PreallocatedPool | 1000000000 | Specify the ram available to store values in Bytes. It must be less than available ram on system where application is executed. You must consider a light overhead due to data to maintain values in memory, it's near to be 10 MB for each million of values. There's no a too large value, it was tested at max at 31 GB on a 32 GB ram machine.
SlabSize | 1000000 | Specify the dimension of each slab in Bytes, that represents the maximum size of a single value. 
GetterThreadNumber | 2 | Specify the number of threads reserved for get operations from memory. 1 is min