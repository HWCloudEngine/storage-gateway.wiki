# description:
This control flow is based the distributed SG.  

However, for the first step implementation, we make some simplification:

1. skip 'arbitrator cluster' steps, but make the mapping info persisted in config file or persist into cinder db (controller).

2. for client located in hypervisor or even inside GUEST OS, there's no need to distribute load to clients.

# create volume flow (client as a service)
![](https://github.com/yinweiishere/pictures/blob/master/storage-gateway/control-flow/create-volume.PNG)

# attach volume flow (client as a service)

# write IO consult arbitrators (sevice distributed only)

