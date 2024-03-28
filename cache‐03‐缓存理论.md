1-Cache Aside旁路缓存策略
同时更新缓存与数据库
一致性较好控制
适合读多写少的场景，不适合写多的场景

2-Read/Write Through读穿/写穿策略
先更新缓存，缓存负责更新数据库

3-WriteBack (write behand) 延迟写回策略
先更新缓存，缓存中旧值被标识为脏数据，定时异步更新数据库；hbase等大数据
一致性差，易丢失数据，
性能好

mysql优化器选择索引的过程查询：optimizer_trace

缓存模式：
https://it.cha138.com/shida/show-132462.html
https://it.cha138.com/javascript/show-76787.html

