天然自带`去重且排序`基因，分布式环境下很好用哦！

Redis的有序集合（sorted set，简称zset）是一个由唯一的成员组成的集合，每个成员都关联一个分数（score），Redis正是通过分数来为集合中的成员进行从小到大的排序。以下是Redis有序集合的主要命令及其用例：

- 添加
`ZADD key score member [score member ...]`
添加一个或多个成员到有序集合，或者更新已存在成员的分数。
用例：ZADD myzset 1 "one"

- 删除命令
`ZREM key member [member ...]`
移除有序集合中的一个或多个成员。
用例：ZREM myzset "one"

- 查询命令
`ZRANGE key start stop [WITHSCORES]`

- 按照索引范围返回有序集合指定区间内的成员，成员按分数值递增（从小到大）顺序排列。
`ZREVRANGE key start stop [WITHSCORES]`
用例：ZRANGE myzset 0 -1 WITHSCORES

- 返回有序集合中指定区间内的成员，通过索引，分数从高到低。
`ZRANGEBYSCORE key min max [WITHSCORES] [LIMIT offset count]`
用例：ZREVRANGE myzset 0 -1 WITHSCORES


- 返回有序集合中分数在[max,min]之间的成员，分数从高到低。
`ZREVRANGEBYSCORE key max min [WITHSCORES] [LIMIT offset count]`
用例：ZREVRANGEBYSCORE myzset 3 1 WITHSCORES

- 获取有序集合的成员数。
`ZCARD key`
用例：ZCARD myzset

- 获取有序集合中成员的分数值。
`ZSCORE key member`
用例：ZSCORE myzset "one"

- 返回有序集合中指定成员的索引。
`ZRANK key member`
用例：ZRANK myzset "one"

- 返回有序集合中成员的逆序索引。
`ZREVRANK key member`
用例：ZREVRANK myzset "one"


- 统计有序集合中分数值在[min,max]之间的成员数量。
`ZCOUNT key min max`
用例：ZCOUNT myzset 1 3


- 添加元素到 Zset：
命令：ZADD <key> <score1> <value1> <score2> <value2> ...
示例：将多个成员元素及其分数值添加到有序集合 myzset 中。
ZADD myzset 90 Alice 85 Bob 88 Carol

- 获取有序集合成员：
命令：ZRANGE <key> <start> <stop> [WITHSCORES]
示例：返回有序集合 myzset 中下标在 <start> 到 <stop> 之间的元素。
ZRANGE myzset 0 -1 WITHSCORES

- 按分数范围获取成员：
命令：ZRANGEBYSCORE <key> <min> <max> [WITHSCORES] [LIMIT offset count]
示例：返回有序集合 myzset 中分数介于 <min> 和 <max> 之间的成员。
ZRANGEBYSCORE myzset 80 90 WITHSCORES LIMIT 0 2

- 增加成员的分数：
命令：ZINCRBY <key> <increment> <value>
示例：为元素 Alice 的分数增加 5。
ZINCRBY myzset 5 Alice

- 删除成员：
命令：ZREM <key> <value>
示例：从有序集合 myzset 中删除元素 Bob。
ZREM myzset Bob

- 统计分数区间内的成员个数：
命令：ZCOUNT <key> <min> <max>
示例：统计有序集合 myzset 中分数在 80 到 90 之间的成员个数。
ZCOUNT myzset 80 90

- 获取成员在有序集合中的排名：
命令：ZRANK <key> <value>
示例：返回元素 Alice 在有序集合 myzset 中的排名（从 0 开始）。
ZRANK myzset Alice