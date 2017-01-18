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
![backup](https://cloud.githubusercontent.com/assets/16913472/22063660/e66d64a8-ddba-11e6-8120-022a40b2bf3f.png)


    