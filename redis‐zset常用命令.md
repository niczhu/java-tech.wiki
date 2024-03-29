天然自带`去重`基因，分布式环境下很好用哦！

Redis的有序集合（sorted set，简称zset）是一个由唯一的成员组成的集合，每个成员都关联一个分数（score），Redis正是通过分数来为集合中的成员进行从小到大的排序。以下是Redis有序集合的主要命令及其用例：

添加和删除命令
ZADD key score member [score member ...]

添加一个或多个成员到有序集合，或者更新已存在成员的分数。
用例：ZADD myzset 1 "one"
ZREM key member [member ...]

移除有序集合中的一个或多个成员。
用例：ZREM myzset "one"
查询命令
ZRANGE key start stop [WITHSCORES]

按照索引范围返回有序集合指定区间内的成员，成员按分数值递增（从小到大）顺序排列。
用例：ZRANGE myzset 0 -1 WITHSCORES
ZREVRANGE key start stop [WITHSCORES]

返回有序集合中指定区间内的成员，通过索引，分数从高到低。
用例：ZREVRANGE myzset 0 -1 WITHSCORES
ZRANGEBYSCORE key min max [WITHSCORES] [LIMIT offset count]

返回有序集合中分数在[min,max]之间的成员。
用例：ZRANGEBYSCORE myzset 1 3 WITHSCORES
ZREVRANGEBYSCORE key max min [WITHSCORES] [LIMIT offset count]

返回有序集合中分数在[max,min]之间的成员，分数从高到低。
用例：ZREVRANGEBYSCORE myzset 3 1 WITHSCORES
ZCARD key

获取有序集合的成员数。
用例：ZCARD myzset
ZSCORE key member

获取有序集合中成员的分数值。
用例：ZSCORE myzset "one"
ZRANK key member

返回有序集合中指定成员的索引。
用例：ZRANK myzset "one"
ZREVRANK key member

返回有序集合中成员的逆序索引。
用例：ZREVRANK myzset "one"
ZCOUNT key min max

统计有序集合中分数值在[min,max]之间的成员数量。
用例：ZCOUNT myzset 1 3