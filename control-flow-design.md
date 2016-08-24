# description:
This control flow is based the distributed SG.  

However, for the first step implementation, we make some simplification:

1. skip 'arbitrator cluster' steps, but make the mapping info persisted in config file or persist into cinder db (controller).

2. for client located in hypervisor or even inside GUEST OS, there's no need to distribute load to clients.

# create volume flow (client as a service)
![create volume](https://github.com/yinweiishere/pictures/blob/master/storage-gateway/control-flow/create-volume.PNG)

1. 图中1：volume controller在收到创卷命令后，先调用该cloud提供的API创建一个块设备，标识为device-uuid1;

2. 图中2：volume controller访问仲裁集群，查询device-uuid1所属的storage gateway client主机信息。

3. 图中3：仲裁集群查看存储在集群内的volume-iscsi-table，若device-uuid1存在，则直接读取其对应的{ SG client1, /dev/sdb, target-iqn1 }。查表结果将返回给volume controller;

4. 图中4：若device-uuid1不存在volume-iscsi-table中，且2中请求带有create标记，则根据一致性哈希计算得出storage gateway client实例，并由该实例已有的device path递增一个盘符得到该卷对应的device path，同时根据主机/端口/volume-uuid拼接出新的iscsi target:target-iqn1，然后将volume-id：{SG client1, /dev/sdb, target-iqn1}作为参数发送给storage gateway client1,要求其进行iscsi配置；

5. 图中5：storage gateway client1 挂载块设备device-uuid1到指定device path: /dev/sdb，并配置iscsi target服务（如TGT），将块设备暴露为指定iscsi target：target-iqn1

6. 图中6：在storage gateway client1配置iscsi target完成后，仲裁集群向volume-iscsi-table中写入表项device-uuid1: { SG client1, /dev/sdb, target-iqn1 },并向volume controller返回该表项；

7. 图中async1：仲裁集群与storage gateway client实例间保持心跳，监控实例状态。当有新的storage gateway client实例加入时，将其加入一致性哈希环的节点中;当有storage gateway client实例退出时，将其移出一致性哈希环。当新增或删除节点时，根据哈希算法调整负载。调整负载由仲裁集群触发，步骤同步骤4，5，6；

# attach volume flow (client as a service)

![attach volume](https://github.com/yinweiishere/pictures/blob/master/storage-gateway/control-flow/attach%20volume.PNG)

1. 图中1：volume controller收到挂卷命令，挂载卷device-uuid1到客户虚拟机Guest VM；

2. 图中2，同上2

3. 图中3，同上3；

4. 图中4，volume controller通知Guest VM去挂载iscsi卷target-iqn1;

5. 图中5：Guest VM通过iscsi向storage gateway client1挂载target-iqn1；

# write IO consult arbitrators (sevice distributed only)

![](https://github.com/yinweiishere/pictures/blob/master/storage-gateway/control-flow/write%20io.PNG)

1. 图中1：Guest VM接收写请求；

2. 图中2：Guest VM通过iscsi协议访问storage gateway client1的iscsi target：target-iqn1(无论Guest VM和storage gateway client分离或合并部署访问方式不变)；

3. 图中3：storage gateway client1查找内部映射，得到target-iqn1对应volume-id为device-uuid1；storage gateway client1访问仲裁集群

4. 图中4：仲裁集群查找自身存储的volume-SG-table,若该volume-id存在于表中，则得到device-uuid1对应的storage gateway service实例为：storage gateway service1，将结果返回storage gateway client1;

5. 图中5：若该volume-id不存在于仲裁集群的volume-SG-table中，且2中请求带有create标记，则仲裁集群根据一致性哈希计算该volume-id分配给某个storage gateway service实例。如，分配device-uuid1给 storage gateway service1。则仲裁集群通知storage gateway service1开始服务device-uuid1, storage gateway service1收到请求后需要加载device-uuid1相关的所有数据；

6. 图中6：storage gateway service1加载device-uuid1相关的数据成功后，回复仲裁集群；仲裁集群更新volume-SG-table,写入表现device-uuid1:storage gateway service1;

7. 图中7：storage gateway client1收到查询结果，和storage gateway service1交互：获取可写的journal file和未replay的journal list;

8. 图中8: storage gateway service1根据仲裁集群分配给自身的volume-id负载列表，向远端同步这些volume-id对应的日志；

9. 图中async1：仲裁集群与storage gatewayservice实例间保持心跳，监控实例状态。当有新的storage gatewayservice实例加入时，将其加入一致性哈希环的节点中;当有storage gateway service实例退出时，将其移出一致性哈希环。当新增或删除节点时，根据哈希算法调整负载。调整负载由仲裁集群触发，步骤同步骤5，6，7；


