# redis


## 淘汰策略

```text
如果 Redis 内存满了，且没有配置淘汰策略，那么写操作会直接报错，数据无法再写入。

淘汰策略分类
策略	                     行为
noeviction	             不删除，直接报错
allkeys-lru	             淘汰所有 key 中最少使用
volatile-lru	         只淘汰有 TTL 的 key
allkeys-random	         随机淘汰
volatile-ttl	         淘汰即将过期的 key
```