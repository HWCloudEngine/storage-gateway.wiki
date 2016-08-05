
# relevant component
* bcache  
in memory cache  
key：offset value： data and len  
    ![bcache](https://cloud.githubusercontent.com/assets/16913472/17243502/c6cc8874-55af-11e6-8139-fedb209dcf06.png)

[wei] relationship between bcache and map should be has a instead of is a?  bcache has a map, with key,value as...

[wei] if the key is offset only, it seems hard to find ranges. Consider key as offset/length/update-seq? 
         
* jcache  
 in memory queue  
 the data in LogEntry share with data in JCacheEntry  
 ![jcache](https://cloud.githubusercontent.com/assets/16913472/17243804/28185512-55b1-11e6-89a2-bcf89aa11a72.png)  

[wei] same here. jcache has a queue?

* jlog  
  journal file  
* block device  
  
# basic workflow  
## write  
 ![io write 1](https://cloud.githubusercontent.com/assets/16913472/17422929/3e048aac-5ae9-11e6-9e2b-fd22beb902de.png)  
issue:  
   whether use immutable and mutable jcache to reduce competition  
   update bcache should consider all possible io case (overlap write etc)  
   data structure should design accurately to cut memory cost
## read  
 ![io_read](https://cloud.githubusercontent.com/assets/16913472/17244366/0528ee38-55b4-11e6-88f6-1d0bacf6b0a1.png)  
issue:  
  whether there is exception cause read data dirty?  

[wei] let's check the algorithm: how to calculate the ranges of read io? it could be part of ranges in cache, part of in block device;

[wei] BTW, we still need consider the case that cache bloating issue.  When replayer replays snapshot journal, it includes local write and remote write.  If this is the case, how to find data in journal files? 

## replay  
 ![io_replay_1](https://cloud.githubusercontent.com/assets/16913472/17423091/936a765e-5aea-11e6-9446-e7db7f01f25e.png) 
issue:  
 after replay log entry, how to control memory free

[wei] should add initialize procedure: load cache from dr server;




