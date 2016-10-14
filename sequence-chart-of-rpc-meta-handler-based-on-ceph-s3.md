###s3 key description  
* /journals/${vol_id}/${counter}: major key, where ${vol_id} represents volume id, ${counter} represents a sequence number, each counter mapping to a journal file, every major key stores a journal file path and the journal's status in its value.  
* /sessions/writer/${vol_id}/${uuid}/${counter}: minor key, where ${uuid} represents a writer's id. This key keeps two message:(1) which journal is opening and (2) who open the journal. when the writer was crashed, dr server will sealed the journals opened by this writer.  
* /sealed/${vol_id}/${counter}: minor key, which indexing the sealed journals, and the sealed journals can be grouped by volume id  
* /recycled/${vol_id}/${counter}: minor key, which mapping to a consumed journal, and journal will be recycled or deleted after a scheduled time  
* /markers/${vol_id}/${type}: major key, which save the producer or consumer markers(latest used journal's name and offset); the ${type} can be:  
    1. REPLAYER, marker of journal replayer, local(source) and remote replayer included;  
    2. REPLICATOR, marker of replicator, mainly used by local replicator to indicate where to start replicating next time  
    3. WRITER, marker of producer, mainly used by remote replicator to indicate the end marker which can be replayed  
* the minor keys have no value  

### get writable volume journals  
![get volume journals](https://cloud.githubusercontent.com/assets/16913478/17876151/7910ffc0-690a-11e6-9d67-5ae6dabb6033.png)
### seal volume journals  
![seal journals](https://cloud.githubusercontent.com/assets/16913478/17876150/790e174c-690a-11e6-8a0c-4fae427a8b14.png)
### get volume journal marker  
![get marker](https://cloud.githubusercontent.com/assets/16913478/17854909/30e658ec-68a8-11e6-849d-c464bdacb486.png)
### update volume journal marker  
![update marker](https://cloud.githubusercontent.com/assets/16913478/17876064/bf93e5f8-6909-11e6-88a2-e79a2ad7ff03.png)
### get cosumer journal list  
![get journals list](https://cloud.githubusercontent.com/assets/16913478/17854908/30e361aa-68a8-11e6-9a38-0fa2a57fd05c.png)
### journals GC  
![journal gc](https://cloud.githubusercontent.com/assets/16913478/17876063/bf0f4df2-6909-11e6-8847-3263de598550.png)  
### replication
![replication](https://cloud.githubusercontent.com/assets/16913478/19335264/9c462784-9134-11e6-901a-4a378cefd8c1.png)
### remote replay  
![replicate_replay](https://cloud.githubusercontent.com/assets/16913478/19217540/1dc25558-8e10-11e6-9afd-29a5717548ee.png)  
### disable volume replication  
![disable_sg_replication](https://cloud.githubusercontent.com/assets/16913478/19382930/dcc36c26-9234-11e6-9a6e-82fe8c357d5a.png)  
### enalbe volume replication  
![enable_sg_replication](https://cloud.githubusercontent.com/assets/16913478/19382931/dcc8c7e8-9234-11e6-88aa-1eecad03616d.png)  
