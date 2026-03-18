# 数据库

## AT

```text
AT模式是Automatic Transaction(自动事务)模式的简称，是分布式事务解决方案SEATA(Simple Extensible Autonomous Transaction Architecture)主推的一种事务模式。

AT模式是一种无侵入的分布式事务解决方案，通过自动生成反向SQL来实现回滚，对业务代码几乎零侵入。
```

```text
核心思想


业务SQL执行前
    ↓
[解析SQL + 记录快照]
    ↓
执行业务SQL
    ↓
[记录反向SQL]
    ↓
全局事务提交/回滚
    ↓
提交：删除快照
回滚：执行反向SQL恢复数据
```


```text
AT模式工作原理



┌─────────────────────────────────────────────────────────────┐
│                     TM(事务管理器)                            │
│                  - 开启全局事务                               │
│                  - 提交/回滚全局事务                           │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    TC(事务协调器)                            │
│                  - 维护全局事务状态                             │
│                  - 协调分支事务提交/回滚                         │
└─────────────────────────────────────────────────────────────┘
          ↗                 ↖                 ↖
    [注册分支]          [注册分支]          [注册分支]
          ↓                   ↓                   ↓
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│    RM(资源管理器) │  │    RM(资源管理器) │  │    RM(资源管理器) │
│    - 订单服务    │  │    - 库存服务    │  │    - 账户服务    │
│    - 执行本地事务 │  │    - 执行本地事务 │  │    - 执行本地事务 │
│    - 写UNDO日志  │  │    - 写UNDO日志  │  │    - 写UNDO日志  │
└─────────────────┘  └─────────────────┘  └─────────────────┘
```


```text
执行流程


// 1. TM开启全局事务
@GlobalTransactional
public void placeOrder(OrderDTO order) {
    // 2. RM1 - 订单服务执行本地事务
    orderService.create(order);
    
    // 3. RM2 - 库存服务执行本地事务  
    inventoryService.deduct(order.getProductId(), order.getQuantity());
    
    // 4. RM3 - 账户服务执行本地事务
    accountService.debit(order.getUserId(), order.getAmount());
    
    // 5. TM提交全局事务
}
```


```text
AT模式的核心机制



1. UNDO_LOG表

每个RM对应的数据库中都需要创建UNDO_LOG表：
CREATE TABLE `undo_log` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `branch_id` bigint(20) NOT NULL,
  `xid` varchar(100) NOT NULL,
  `context` varchar(128) NOT NULL,
  `rollback_info` longblob NOT NULL,
  `log_status` int(11) NOT NULL,
  `log_created` datetime NOT NULL,
  `log_modified` datetime NOT NULL,
  `ext` varchar(100) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `ux_undo_log` (`xid`,`branch_id`)
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;


2. 数据快照机制

@Service
public class AtModeExample {
    
    @Autowired
    private DataSource dataSource;
    
    // AT模式自动处理的流程
    public void executeBusinessLogic() {
        // 【阶段1】业务SQL执行前
        Connection conn = dataSource.getConnection();
        
        // 1. 解析SQL，生成查询条件
        //    UPDATE product SET stock = stock - 1 WHERE id = 1
        
        // 2. 自动执行查询，获取前镜像
        //    SELECT * FROM product WHERE id = 1;
        //    前镜像：id=1, stock=100, name='商品1'
        
        // 3. 执行业务SQL
        //    UPDATE product SET stock = 99 WHERE id = 1;
        
        // 4. 获取后镜像
        //    SELECT * FROM product WHERE id = 1;
        //    后镜像：id=1, stock=99, name='商品1'
        
        // 5. 生成UNDO日志
        //    {
        //      "before": {"stock": 100},
        //      "after": {"stock": 99},
        //      "sql": "UPDATE product SET stock = ? WHERE id = ?"
        //    }
        
        // 6. 提交本地事务（同时写入UNDO_LOG）
        conn.commit();
        
        // 【阶段2】根据全局事务结果
        if (globalSuccess) {
            // 删除UNDO_LOG记录
        } else {
            // 执行UNDO_LOG中的反向SQL
            // UPDATE product SET stock = 100 WHERE id = 1;
        }
    }
}
```

```text
AT模式的优缺点



优点
✅ 零侵入：只需添加@GlobalTransactional注解
✅ 自动补偿：自动生成反向SQL，无需手动编写
✅ 强一致：基于数据库本地事务，保证ACID
✅ 开发效率高：像写本地事务一样写分布式事务

缺点
❌ 性能开销：需要额外的快照查询和UNDO_LOG写入
❌ 脏写问题：并发修改同一数据可能造成脏写
❌ 不支持大字段：TEXT/BLOB类型可能无法记录完整快照
❌ 数据库限制：仅支持支持ACID的关系型数据库
```

```text
脏写问题及解决方案




// 全局事务1
@GlobalTransactional
public void business1() {
    accountMapper.decrease(1, 100);  // 对账户1进行, 扣减100
    // ... 其他操作
}

// 全局事务2
@GlobalTransactional  
public void business2() {
    accountMapper.decrease(1, 50);   // 对账户1进行, 同时扣减50
}


解决方案：全局锁

-- SEATA自动添加的全局锁表
CREATE TABLE `lock_table` (
  `row_key` varchar(128) NOT NULL,
  `xid` varchar(96) NOT NULL,
  `transaction_id` bigint(20) DEFAULT NULL,
  `branch_id` bigint(20) NOT NULL,
  `resource_id` varchar(256) DEFAULT NULL,
  `table_name` varchar(32) DEFAULT NULL,
  `pk` varchar(36) NOT NULL,
  `status` tinyint(4) NOT NULL DEFAULT '0',
  PRIMARY KEY (`row_key`),
  KEY `idx_branch_id` (`branch_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;


// 处理脏写的机制
public void handleDirtyWrite() {
    // 1. 尝试获取全局锁
    boolean lockAcquired = tryGetGlobalLock("account:1");
    
    if (!lockAcquired) {
        // 2. 如果获取失败，说明有其他全局事务在操作
        //    等待或重试
        waitAndRetry();
    }
    
    // 3. 获取锁成功，执行业务
    executeBusiness();
}
```