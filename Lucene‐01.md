索引详解：
索引结构：    
- https://www.6aiq.com/article/1564413040138
- https://www.6aiq.com/article/1564413209435
- https://www.6aiq.com/article/1627091326793

创建索引的流程： 
- https://www.6aiq.com/article/1564413366882

一个Document写到Lucene中，大致涉及如下六大处理过程：
1. 处理需要存储的Fields
2. 构建正向索引
3. 对Field进行分词，构建倒排索引和TermVectors
4. 处理Points类型字段(6.0以后的版本)
5. 保存分词字段的Norms信息
6. Flush生成Segment，完成数据持久化存储