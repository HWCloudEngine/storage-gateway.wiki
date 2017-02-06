## Replication model ##

Storage Gateway adopts different replication model with standard cinder.

In cinder replication (Newton), there's only one volume working both as source and target.  It's the backend's responsibility to allocate target storage, where usually the single volume in cinder actually is mapped to two 'volumes' in backend.

This model is fine for normal storage backend.  However, for storage gateway, which doesn't actually manage storage volumes but only decorates DR functionalities for storage volumes, it should NOT allocate the target volume for user.  Plus, user should be free to choose its target volume type,region/AZ and other extra specs.

So for SG, the replication feature introduces another object: replication object, which is the combination of two (multiple in future) SG enabled volumes.  We maintain both replication object status, and its member volumes replicate status at the same time.

## Replication status transition ##

red transitions are temporarily NOT implemented;

![replication status](https://github.com/yinweiishere/pictures/blob/master/storage-gateway/control-flow/replication%20status.png)


## Volume replicate status transition ##

red transitions are temporarily NOT implemented;

![volume replicate status](https://github.com/yinweiishere/pictures/blob/master/storage-gateway/control-flow/volume%20replicate%20status.png)

