
# relevant component
* bcache  
in memory cache  
    ![bcache_2](https://cloud.githubusercontent.com/assets/16913472/17423707/7b2b0414-5aef-11e6-9391-98fad31431f3.png)

[wei] relationship between bcache and map should be has a instead of is a?  bcache has a map, with key,value as...

[wei] if the key is offset only, it seems hard to find ranges. Consider key as offset/length/update-seq? 
         
* jcache  
 in memory queue  
   ![jcache_1](https://cloud.githubusercontent.com/assets/16913472/17423789/4f35b93e-5af0-11e6-95cc-90c3b514f9a0.png)  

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

## cache manage  
  when bcache memory is over threshold, we should free memory(only free data, meta data in bcache not free)  
  ![cache manage](https://cloud.githubusercontent.com/assets/16913472/17424125/7622fff4-5af3-11e6-8d80-5b91559330a2.png)
  issue:
     in fact, the cache manage is not needed,  when add journal writer add bentry to bcahce, if bcache memory over threshod, then make bentry point to jentry







