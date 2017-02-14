## high-level architecture
![high-level](https://cloud.githubusercontent.com/assets/14071018/21464928/f8b5d124-c9c7-11e6-8fb1-eb46ba30650a.png)

## database tables
* volume

| Filed              | Type    | Nullable | Key     | Default | Extra
|:--                 |:--      |:--       |:--      |:--      |:-- 
| id                 | uuid    | false    | PRI     |         |          |
| status             | varchar | true     |         |         |          |
| replicate_status   | varchar | true     |         |         |          |
| replication-zone   | varchar | true     |         |         |          |
| replication_id     | uuid    | true     |         |         |          |
| peer_volume        | varchar | true     |         |         |          |
| previous_status    | varchar | true     |         |         |          |
| replicate_mode     | varchar | true     |         |         |          |
| access_mode        | varchar | true     |         |         |          |

* replication

| Filed              | Type    | Nullable | Key     | Default | Extra
|:--                 |:--      |:--       |:--      |:--      |:-- 
| id                 | uuid    | false    | PRI     |         |          |
| status             | varchar | true     |         |         |          |
| master_volume      | uuid    | true     | MUL     |         |          |
| slave_volume       | uuid    | true     | MUL     |         |          |

* checkpoint

| Filed              | Type    | Nullable | Key     | Default | Extra
|:--                 |:--      |:--       |:--      |:--      |:-- 
| id                 | uuid    | false    | PRI     |         |          |
| status             | varchar | true     |         |         |          |
| master_snapshot    | uuid    | true     | MUL     |         |          |
| slave_snapshot     | uuid    | true     | MUL     |         |          |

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
| checkpoint_id      | uuid    | true     |         |         |          |

* backup

| Filed              | Type    | Nullable | Key     | Default | Extra
|:--                 |:--      |:--       |:--      |:--      |:-- 
| id                 | uuid    | false    | PRI     |         |          |
| volume_id          | uuid    | false    | MUL     |         |          |
| status             | varchar | true     |         |         |          |
| size               | int     | true     |         |         |          |
| availability-zone  | varchar | true     |         |         |          |
| type               | varchar | true     |         |         |          |
| destination        | varchar | true     |         |         |          |

## class-modal
![class-modal](https://cloud.githubusercontent.com/assets/14071018/21446038/3c0a9076-c8fc-11e6-8c19-ee954877d85b.png)

## api-class
![api-class](https://cloud.githubusercontent.com/assets/14071018/21446046/4ef801c8-c8fc-11e6-9d2d-11c92ef43a90.png)

##  api sequences
### volume apis
* enable-sg
![enable-sg](https://cloud.githubusercontent.com/assets/14071018/21464879/22387382-c9c6-11e6-883b-014732b01bba.png)

[wei]
Consider cinder's reference to SG table: 1. detach cinder volume while sg_status enabled; 2. disabled sg volume could be a garbage in sg table, similar to deleted cinder volume; 

* disable-sg
![disable-sg](https://cloud.githubusercontent.com/assets/14071018/21464880/35b30814-c9c6-11e6-93a7-ba050ca917b5.png)

### replication/replicate apis
* create-replication
![create-replication](https://cloud.githubusercontent.com/assets/14071018/21465040/ccb4ad0c-c9cc-11e6-800c-610ec1079e4e.png)

* delete_replication
![delete-replication](https://cloud.githubusercontent.com/assets/14071018/21465043/e61a0ada-c9cc-11e6-85ad-c92ba2f9fbe2.png)

* disable_replication
![disable-replication](https://cloud.githubusercontent.com/assets/14071018/21465046/f0ef843a-c9cc-11e6-980c-a6826dc1ee9b.png)

* enable_replication
![enable-replication](https://cloud.githubusercontent.com/assets/14071018/21465047/fd1a4b50-c9cc-11e6-8859-2414f838cc9c.png)

* failover_replication
![failover-replication](https://cloud.githubusercontent.com/assets/14071018/21465054/1961af56-c9cd-11e6-871e-09e10bf6dc39.png)

* reverse_replication
![reverse-replication](https://cloud.githubusercontent.com/assets/14071018/21465056/263b90e8-c9cd-11e6-8c7e-9e200126c0a2.png)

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