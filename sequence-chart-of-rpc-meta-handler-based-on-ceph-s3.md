###s3 key description  
* /journals/${vol_id}/${counter}: major key, where ${vol_id} represents volume id, ${counter} represents a sequence number, each counter mapping to a journal file, every major key stores a journal file path and the journal's status in its value.  
* /sessions/writer/${vol_id}/${uuid}/${counter}: minor key, where ${uuid} represents a writer's id. This key keeps two message:(1) which journal is opening and (2) who open the journal. when the writer was crashed, dr server will sealed the journals opened by this writer.  
* /sealed/${vol_id}/${counter}: minor key, which indexing the sealed journals, and the sealed journals can be grouped by volume id  
* /recycled/${vol_id}/${counter}: minor key, which mapping to a consumed journal, and journal will be recycled or deleted after a scheduled time  
* /markers/${vol_id}/${type}/${role}: major key, which save the producer or consumer markers(latest used journal's name and offset);   
the ${type} can be:  
    1. consumer,which save the marker where to start consuming next time  
    2. producer,which save the end marker where consuming to  
the ${role} can be:  
    1. REPLAYER, which replay journals to local volume;  
    2. REPLICATOR, which replicate journals to remote sg site   
* /volumes/primary/${vol_id}/info, which records volume state,secondary volume id,etc.  
* the minor keys have no value  

### get writable volume journals  
![get volume journals](https://cloud.githubusercontent.com/assets/16913478/19472164/ba443762-9558-11e6-978a-9e1ddbddadd5.png)
### seal volume journals  
![seal journals](https://cloud.githubusercontent.com/assets/16913478/19472167/ba704d98-9558-11e6-8426-7281fac4f839.png)
### get volume journal marker  
![get marker](https://cloud.githubusercontent.com/assets/16913478/19472176/baeab196-9558-11e6-8fd1-afdf1c952a93.png)
### update volume journal marker  
![update marker](https://cloud.githubusercontent.com/assets/16913478/19472165/ba6c4cc0-9558-11e6-8abe-9475ca50c034.png)
### get cosumer journal list  
![get journals list](https://cloud.githubusercontent.com/assets/16913478/19472174/bac37d74-9558-11e6-8786-a34154bacba1.png)
### journals GC  
![journal gc](https://cloud.githubusercontent.com/assets/16913478/19472163/ba4143d6-9558-11e6-8495-8ea533f76775.png)  
### replication
![replication](https://cloud.githubusercontent.com/assets/16913478/19472169/ba75d786-9558-11e6-9a81-cd1b70fcfc5e.png)
### remote replay  
![replicate_replay](https://cloud.githubusercontent.com/assets/16913478/19472168/ba7067e2-9558-11e6-8751-26b8cb41290f.png)
### disable volume replication  
![disable_sg_replication](https://cloud.githubusercontent.com/assets/16913478/19472177/bb5b9172-9558-11e6-986d-f261e02a533b.png)  
### enalbe volume replication  
![enable_sg_replication](https://cloud.githubusercontent.com/assets/16913478/19472171/ba93fdd8-9558-11e6-9707-6c9abe7a95e9.png)  
### fault handle:volume state  
![fault_handle_recover_volume_state](https://cloud.githubusercontent.com/assets/16913478/19472175/bac71a10-9558-11e6-8c34-4787cc57aa0a.png)
### fault handle:replayer  
![fault_handle_recover_replayer](https://cloud.githubusercontent.com/assets/16913478/19472172/ba9c2a94-9558-11e6-9753-f4d8473c1183.png)
### fault handle:replicator
![fault_handle_recover_replicator](https://cloud.githubusercontent.com/assets/16913478/19472173/baac0d42-9558-11e6-9d28-de64b1395ccd.png)