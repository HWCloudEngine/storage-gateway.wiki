# solution:
## 1. lightly coupled with snapshot
     pros:  ease implement
     cons:  lots of code redundant with snapshot
            waste storage space

## 2. tightly coupled with snapshot
     pros:  reduce code redundant with snapshot
            save storage space, snapshot may common refer backup data
     cons:  reduce code readability
# decision:
     choose solution 2

# procedure:
## create backup  
![backup](https://cloud.githubusercontent.com/assets/16913472/22089864/eb8c0ab6-de28-11e6-9985-f706c3f642a7.png)  
### issue  
    maintain backup meta and snapshot meta together or divided  
    effective solve the backup meta and snapshot meta update collision


    