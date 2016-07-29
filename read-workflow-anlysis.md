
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
 ![io write](https://cloud.githubusercontent.com/assets/16913472/17244339/dd63c92c-55b3-11e6-9ab5-920ab865524f.png)  
## read  
 ![io_read](https://cloud.githubusercontent.com/assets/16913472/17244366/0528ee38-55b4-11e6-88f6-1d0bacf6b0a1.png)  
## replay  
 ![io_replay](https://cloud.githubusercontent.com/assets/16913472/17244382/17c741c0-55b4-11e6-9535-bccdffd20d65.png)  




