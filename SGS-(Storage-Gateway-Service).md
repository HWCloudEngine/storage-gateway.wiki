## high-level architecture
![high-level](https://cloud.githubusercontent.com/assets/14071018/21425856/7febd28a-c886-11e6-8107-b40b8210099b.png)

[wei] 
1. arbitrator is not a module of SGS manager but a module of SG?

2. SG driver should communicate with arbitrator and SG client?

## database tables
* volume

| Filed              | Type    | Nullable | Key     | Default | Extra
|:--                 |:--      |:--       |:--      |:--      |:-- 
| id                 | uuid    | false    | PRI     |         |          |
| availability-zone  | varchar | true     |         |         |          |
| replication-zone   | varchar | true     |         |         |          |
| size               | int     | true     |         |         |          |
| sg_status          | varchar | true     |         |         |          |
| replicate_status   | varchar | true     |         |         |          |
| replicate_peer     | uuid    | true     |         |         |          |
| replicate_mode     | varchar | true     |         |         |          |
| access_mode        | varchar | true     |         |         |          |

[wei] 
1. SG won't overwrite az nor size. Don't maintain redundant fields in cinder and SG tables.

2. Beyond keeping replicate_peer, we should keep reference to table replication as well. Persist replication Id to keep relation to replication table, in case disable SG while it's still included in a replication.

3. Merge replicate status with sg_status (status).  Check available/attached volume transit to status enabled replication etc.  Same as backup/snapshot, You don't need a separate status.

* replication

| Filed              | Type    | Nullable | Key     | Default | Extra
|:--                 |:--      |:--       |:--      |:--      |:-- 
| id                 | uuid    | false    | PRI     |         |          |
| status             | varchar | true     |         |         |          |
| master_volume      | uuid    | true     |         |         |          |
| slave_volume       | uuid    | true     |         |         |          |

* volume_attachment

| Filed              | Type    | Nullable | Key     | Default | Extra
|:--                 |:--      |:--       |:--      |:--      |:-- 
| id                 | uuid    | false    | PRI     |         |          |
| volume_id          | uuid    | false    | MUL     |         |          |
| instance_id        | uuid    | true     |         |         |          |
| attach_status      | varchar | true     |         |         |          |
| attach_mode        | varchar | true     |         |         |          |

* snapshot

| Filed              | Type    | Nullable | Key     | Default | Extra
|:--                 |:--      |:--       |:--      |:--      |:-- 
| id                 | uuid    | false    | PRI     |         |          |
| volume_id          | uuid    | false    | MUL     |         |          |
| status             | varchar | true     |         |         |          |
| availability-zone  | varchar | true     |         |         |          |
| replication-zone   | varchar | true     |         |         |          |

* backup

| Filed              | Type    | Nullable | Key     | Default | Extra
|:--                 |:--      |:--       |:--      |:--      |:-- 
| id                 | uuid    | false    | PRI     |         |          |
| volume_id          | uuid    | false    | MUL     |         |          |
| status             | varchar | true     |         |         |          |
| size               | int     | true     |         |         |          |
| availability-zone  | varchar | true     |         |         |          |
| replication-zone   | varchar | true     |         |         |          |

* sg-client

| Filed              | Type    | Nullable | Key     | Default | Extra
|:--                 |:--      |:--       |:--      |:--      |:-- 
| id                 | uuid    | false    | PRI     |         |          |
| availability-zone  | varchar | true     |         |         |          |
| replication-zone   | varchar | true     |         |         |          |
| status             | varchar | true     |         |         |          |

[wei] why persist sg client in DB?

* sg-attachment

| Filed              | Type    | Nullable | Key     | Default | Extra
|:--                 |:--      |:--       |:--      |:--      |:-- 
| id                 | uuid    | false    | PRI     |         |          |
| sg_id              | uuid    | false    | MUL     |         |          |
| volume_id          | uuid    | false    | MUL     |         |          |
| mountpoint         | varchar | true     |         |         |          |

## class-modal
![class-modal](https://cloud.githubusercontent.com/assets/14071018/21446038/3c0a9076-c8fc-11e6-8c19-ee954877d85b.png)

## api-class
![api-class](https://cloud.githubusercontent.com/assets/14071018/21446046/4ef801c8-c8fc-11e6-9d2d-11c92ef43a90.png)

##  api sequences
### volume apis
* enable-sg
![enable-sg](https://cloud.githubusercontent.com/assets/14071018/21424836/31ffa0b6-c880-11e6-8cd2-bc747baf7295.png)

[wei]
1. why get sg_client in cascading layer? sg_client may get restarted/failed time by time, don't persist them in control plane, it's SG cluster's own business;
2. Consider cinder's reference to SG table: 1. detach cinder volume while sg_status enabled; 2. disabled sg volume could be a garbage in sg table, similar to deleted cinder volume; 

* disable-sg
![disable-sg](https://cloud.githubusercontent.com/assets/14071018/21424862/6445747e-c880-11e6-91f3-ea415d51b440.png)

### replication/replicate apis
* create-replication
![create-replication](https://cloud.githubusercontent.com/assets/14071018/21424872/7f86da20-c880-11e6-881c-ae89c591296e.png)

* delete_replication
![delete-replication](https://cloud.githubusercontent.com/assets/14071018/21424898/bb1676ae-c880-11e6-9b8a-695e56da63da.png)

* disable_replication
![disable-replication](https://cloud.githubusercontent.com/assets/14071018/21424915/dcbcca1a-c880-11e6-92e4-ea9a7e804a2d.png)

* enable_replication
![enable-replication](https://cloud.githubusercontent.com/assets/14071018/21424926/edf01ad0-c880-11e6-8923-c926aa95ab2c.png)

* failover_replication
![failover-replication](https://cloud.githubusercontent.com/assets/14071018/21424936/03232d2a-c881-11e6-9111-61ac9d1c1273.png)

* reverse_replication
![reverse-replication](https://cloud.githubusercontent.com/assets/14071018/21424949/1344b23c-c881-11e6-8afa-b2b60ab02664.png)

### snapshot apis
* create_snapshot
![create-snapshot](https://cloud.githubusercontent.com/assets/14071018/21424972/33c77670-c881-11e6-96d6-938f19d6781a.png)

* delete_snapshot
![delete-snapshot](https://cloud.githubusercontent.com/assets/14071018/21424973/36aa0222-c881-11e6-9cd6-b8319b563e22.png)

### backup apis
* create_backup
![create-backup](https://cloud.githubusercontent.com/assets/14071018/21424983/532d2fe6-c881-11e6-9d03-c8b825f8e77b.png)

* delete_backup
![delete-backup](https://cloud.githubusercontent.com/assets/14071018/21425007/5f4ebf1a-c881-11e6-90ed-3e3e2080fa78.png)

* restore_backup
![restore-backup](https://cloud.githubusercontent.com/assets/14071018/21425023/6e6f5afe-c881-11e6-9290-3106d3908b02.png)
