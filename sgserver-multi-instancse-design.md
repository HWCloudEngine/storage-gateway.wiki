## 一、sgserver多实例设计
多实例服务中主要核心解决以下问题
### 1、client到server的实例映射问题
引入第三方仲裁模块（如Zookeeper/Openstack Tooz/dsware CM模块等），提供某种选择server的算法（如一致性hash）实现请求分发的负载均衡。
说明：因CM模块与dsware存在耦合，Tooz对Zookeeper实现了封装，并在混合云监控模块使用，目前暂定使用Tooz
### 2、server多实例的集群视图变化
使用Tooz通过与server建立循环定时的心跳机制，watch每个server的增删变化，并且注册回调函数，通知剩余存活的server执行某种应对操作。
### 3、server集群视图变化后的数据rebalance
server本身的逻辑是无状态的，server管理的所有数据对象（volume/snapshot/backup/replication等）的元数据都持久化到后端共享存储（RockDB/S3等）。但是为提升服务性能，每个server内存中将缓存其管理的数据对象的元数据副本，所以server又变成有状态了。当某个server不可用（crash或网络隔离）之后需要由其他server来接管其所有元数据，并从后端共享存储中加载到内存。

我们采用一致性hashring的方式来实现数据的最小范围重分布，一致性hash原理可参见[《consistent hashing》](http://blog.csdn.net/cywosp/article/details/23397179/)
### 4、角色信息
为清晰理解整个系统中的概念，我们给出以下说明
* node：节点，一个server实例，一般由IP+Port进行唯一标示。可以是server运行所在的物理机/虚拟机。
* vnode：虚拟节点，在一致性hash中为了更好地打散数据分布，实现负载均衡引入的概念。可参见[《平衡性》](http://blog.csdn.net/cywosp/article/details/23397179/)
* partition：数据分片，为了快速加载某个node管理的元数据，我们将元数据管理进行了2层映射，由（node-->元数据）的映射方式更改为（node-->partition-->元数据）。这样做的好处是，仲裁模块Tooz只需要维护极少量的node-->partition的映射关系。

### 5、关键映射
* node<-->vnode：
采用一致性hash计算，默认每个node对应32个vnode，vnode信息不需要对外暴露，只在Tooz内部使用。
* volume<-->partition: 
采用固定数量的partition的方式，默认为1024个partition。采用**取余**的方式进行映射。
公式：hash(volume)%1024=partition_id
* partition<-->node: 
  1. 计算方式：

    hash(partition_id)-->找最近的vnode节点-->node。(一致性hash原理计算)

    node-->partitions列表采用映射表（保存在Tooz内存中，如果丢失则通过计算重建）
  2. 初始化：因为我们固定了partition数量，当系统启动，node节点数固定之后，就可以计算出所有partition和node的映射关系。
  3. 更新：当node发生增删时，需要重新计算partition和node的映射关系。
  4. 性能影响：因为partition数量和node数量不大，并且只有node视图发生变化才触发更新操作，所以整体的更新不会成为系统瓶颈。

## 二、疑难点分析
### 1、节点切换时IO Fencing
虽然Tooz可以实现集群管理，当有节点增删的时候，通知剩余的存活节点进行后事处理。但是因为网络隔离的存在，可能有node和Tooz断开连接，但是node和后端共享存储还有IO正在下发。此时如果其他node接管其业务，就会存在两个node写一个对象，即IO fencing。
处理此问题方法有：
* 硬件锁抢占法：常用方法可使用SCSI设备硬件锁，可以彻底解决IO fencing问题，但需要SCSI硬件支持，只有获取SCSI锁才能写设备，否则只能等待。SCSI还支持抢占，其他节点调用抢占命令来接管原节点IO。
* 超时等待法：处于网络隔离状态的节点，感知到与Tooz心跳断开，采取停止下发io的操作，并“自杀”退出。其他node等待一段时间（通常为预估的最大IO时间延迟），然后再进行数据接管。还是有一定概率存在IO fencing的问题。
* 超时等待+软件锁法：我们的场景中应该需要小于等于partition粒度的锁才能防止IO fencing。对partition内部的DB加文件锁，其他节点等待原节点释放write锁之后，再接管其IO。

### 2、Tooz接口扩充
Tooz目前只提供了3个基本功能（集群管理，分布式锁，选主），虽然接口简洁，部署简单，调用起来也很方便。但是Tooz只有get_node(data)获取node信息的接口，并没有get_partitions(nodes)获取partitions集合的接口。所以需要对开源项目Tooz进行接口扩展，这是否会对产品化造成影响？
Tooz作为python库，只有python API。我们sgserver使用的c++编写，该如何对接？

### 3、sgserver元数据存储方式统一
目前snapshot和backup的元数据存放在rockDB中，volume和relication的元数据放在S3中，两种存储方式需要统一，sgserver在多实例管理时才能行为统一处理sgserver和partition的映射关系。

### 4、现有代码流程变更
* sgclient端：访问Tooz获取node模块，Tooz检测到node不可服务之后重试获取node模块，
* sgserver集群：sgserver与Tooz心跳模块(heartbeat)，sgserver对集群的watch模块(watch_join/leave_group),Tooz对于partition和node的rebalance模块。
* sgserver“自杀”流程：当sgserver与Tooz断开之后，sgserver需要进入停止接受sgclient发来的新请求，以最小粒度为单位尽快停止正在进行的io请求，停止所有的后台定时任务。

## 三、多实例UML时序图
![multi-server instance](https://github.com/hgqislub/pictures/blob/master/storage-gateway/multi%20server%20instance.png)