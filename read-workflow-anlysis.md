
# relevant component
* bcache  
in memory cache  
key：offset value： data and len  
    ![bcache](https://cloud.githubusercontent.com/assets/16913472/17243502/c6cc8874-55af-11e6-8139-fedb209dcf06.png)
         
* jcache  
 in memory queue  
 the data in LogEntry share with data in JCacheEntry  
 ![jcache](https://cloud.githubusercontent.com/assets/16913472/17243804/28185512-55b1-11e6-89a2-bcf89aa11a72.png)  
* jlog  
  journal file  
* block device  
  
# basic workflow  
## write  
 ![io write](https://cloud.githubusercontent.com/assets/16913472/17244540/fd09b844-55b4-11e6-9de7-df42b2404724.png)  

issue:  
   whether use immutable and mutable jcache to reduce competition  
   update bcache should consider all possible io case (overlap write etc)  
   data structure should design accurately to cut memory cost
## read  
 ![io_read](https://cloud.githubusercontent.com/assets/16913472/17244366/0528ee38-55b4-11e6-88f6-1d0bacf6b0a1.png)  
issue:  
  whether there is exception cause read data dirty?  
## replay  
 ![io_replay](https://cloud.githubusercontent.com/assets/16913472/17244382/17c741c0-55b4-11e6-9535-bccdffd20d65.png)  
issue:  
 after replay log entry, how to control memory free




