![replication control](https://cloud.githubusercontent.com/assets/16913478/22004614/15740550-dc98-11e6-9f85-dd82f79b0598.png)
# 调用流程：
sgs 发起 

1. ReplicationCtrl：EnableReplication/DisableReplication
2. Volume: hold_producer_marker
3. SnapshotProxy：create_snapshot,增加replication snap type
3.1 SnapshotInnerCtrol:Create
3.2 SanpshotMgr:Create
3.3 SnapshotMds
4. SnapshotProxy:query_snapshot 获取snap journal marker
4. ReplicateInnerCtrlClient:enableReplication/DisableReplication
5. Volume:unhold_producer_marker 
return

replayer回放： 

1. JournalReplayer:handle_ctrl_cmd
2. ReplicateInnerCtrlClient:report_replication_snap_entry 
2.1 RepInnerCtrl:report_replication_snap_entry
2.2 VolumeMetaManger:read_volume_meta
3. SnapshotProxy:create_transction
3.1 SnapshotInnerControl:Update
3.2 SnapshotMgr:Update
3.3 SnapshotMds:update
如何确定快照是否需要创建（COW）？
--由report_replication_snap_entry带回是否需要创建（true/false），传递给SnapshotProxy
--现有逻辑依赖SnapshotMds逻辑检查是否创建