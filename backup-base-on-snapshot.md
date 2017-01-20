# solution:
## 1. lightly coupled with snapshot
     pros:  ease implement
     cons:  lots of code redundant with snapshot
            waste storage space

## 2. tightly coupled with snapshot
     pros:  reduce code redundant with snapshot
            save storage space, snapshot may common refer backup data
     cons:  reduce code readability
## 3. decision:
     choose solution 2

# procedure:
## create backup  
  ![backup](https://cloud.githubusercontent.com/assets/16913472/22093125/129c720c-de3e-11e6-920a-b4f5daba6475.png)
### issue  
    maintain backup meta and snapshot meta together or divided  
    effective solve the backup meta and snapshot meta update collision
    backup meta and data store in out band storage or path provided by user
    backup meta and data store in object in object system or file in file system
### current
    backup object and snapshot object store individually, current not share for ease implement  
    adopt async backup
### future  
    backup object and snapshot object share the same
    fully backup should sense which data invalid(file system sense or other), reduce backup data
## delete backup  
![delete_bakup](https://cloud.githubusercontent.com/assets/16913472/22097110/533e249c-de5a-11e6-9f29-802e61ff3b9f.png)
## restore backup  
![restore_backup](https://cloud.githubusercontent.com/assets/16913472/22097579/bda8637c-de5c-11e6-842d-92b63e98df8d.png)
## query backup


    