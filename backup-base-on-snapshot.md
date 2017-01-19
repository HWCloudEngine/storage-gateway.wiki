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
  ![backup](https://cloud.githubusercontent.com/assets/16913472/22090224/51240872-de2b-11e6-8d68-0f7bfb59c270.png)
### issue  
    maintain backup meta and snapshot meta together or divided  
    effective solve the backup meta and snapshot meta update collision


    