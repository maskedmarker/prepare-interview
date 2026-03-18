# 数据库

## ACID
```text
原子性（Atomicity）
原子性是指事务包含的所有操作要么全部成功，要么全部失败回滚.



一致性（Consistency）
事务执行前后，数据库必须始终处于“合法状态”，满足所有定义的约束规则。
完整性约束（Integrity Constraints）: 主键约束（Primary Key）/外键约束（Foreign Key）/唯一约束（Unique）/非空约束（NOT NULL）
触发器/检查约束（CHECK）

数据库如何帮助实现一致性:
约束机制: PK / FK / UNIQUE / CHECK
事务机制: BEGIN / COMMIT / ROLLBACK
并发控制: MVCC/锁（行锁 / 表锁）
日志机制: redo log（崩溃恢复）,undo log（回滚）

(备注: 检查约束指的是 一种用于保证字段值满足指定条件的数据库完整性约束，在插入或更新数据时由数据库自动校验，只有满足条件的数据才能写入，从而保证数据的一致性)


隔离性（Isolation）
并发事务之间互不干扰
防止: 脏读/不可重复读/幻读



持久性（Durability）
提交后不丢数据
依赖: WAL（redo log）/fsync
```

```text
隔离性分为: read-uncommitted	/read-committed/ repeatable-read/serializable


事务隔离级别                   脏读        不可重复读       幻读
读未提交 read-uncommitted      是          是             是
不可重复读 read-committed      否          是             是
可重复读 repeatable-read       否          否             是
串行化 serializable            否          否             否


不可重复读：事务 A 多次读取同一数据，事务 B 在事务 A 多次读取的过程中，对数据作了更新并提交，导致事务 A 多次读取同一数据时，结果因此本事务先后两次读到的数据结果会不一致(指的是同一行数据的字段值有不一样).
幻读：幻读解决了不重复读，保证了同一个事务里，查询的结果都是事务开始时的状态（一致性）. (不仅同一行数据的字段值都不能变化,而且也不能新增行/缺少行)

小结：不可重复读的和幻读很容易混淆，不可重复读侧重于修改，幻读侧重于新增或删除。解决不可重复读的问题只需锁住满足条件的行，解决幻读需要锁表。
```

## 存储引擎

```text
MyISAM

MyISAM 不支持事务（Transaction）
MyISAM 缺失关键机制:没有 redo log / undo log, 没有 MVCC, 只有表级锁
```

```text
InnoDB

InnoDB 是怎么实现事务的（undo log + redo log + MVCC）
```

## InnoDB

```text
聚合索引(Clustered Index) / 非聚合索引(Non-Clustered Index / 二级索引)

聚簇索引: 索引的叶子节点 = 数据本身（整行数据）
非聚簇索引: 索引的叶子节点 ≠ 数据，而是“指向数据的引用”.  (在 InnoDB 中这个“引用”其实是 主键值（PK）)


聚集索引表记录的排列顺序和索引的排列顺序一致，所以查询效率快，只要找到第一个索引值记录，其余就连续性的记录在物理也一样连续存放。
```

## 主从复制

```text
主从复制的几种方式
同步复制/半同步复制/异步复制

同步复制
master的变化，必须等待 slave-1,slave-2,…,slave-n 完成后才能提交事务

半同步复制
master 只保证 slaves 中的一个操作成功，就提交事务，其他 slave 不管.

异步复制
master 只需要完成自己的数据库操作即可,不管slave.
```


## 高并发环境解决方案

```text
现有解决方式：水平分库分表，由单点分布到多点数据库中，从而降低单点数据库压力。
集群方案：解决 DB 宕机带来的单点 DB 不能访问问题。
读写分离策略：极大限度提高了应用中 Read 数据的速度和并发量。无法解决高写入压力。
```