# 索引详解：
# 索引结构：    
- https://www.6aiq.com/article/1564413040138
- https://www.6aiq.com/article/1564413209435
- https://www.6aiq.com/article/1627091326793

# 创建索引的流程： 
- https://www.6aiq.com/article/1564413366882

一个Document写到Lucene中，大致涉及如下六大处理过程：
1. 处理需要存储的Fields
2. 构建正向索引
3. 对Field进行分词，构建倒排索引和TermVectors
4. 处理Points类型字段(6.0以后的版本)
5. 保存分词字段的Norms信息
6. Flush生成Segment，完成数据持久化存储

写索引时事务语义使用两阶段提交
```java
package org.apache.lucene.index;
import java.io.IOException;
public interface TwoPhaseCommit {
    long prepareCommit() throws IOException;
    long commit() throws IOException;
    void rollback() throws IOException;
}

```

# 查询索引过程
 Lucene 倒排索引的查询步骤：

通过 Term Index 数据（.tip文件）中的 StartFP 获取指定字段的 FST
通过 FST 找到指定 Term 在 Term Dictionary（.tim 文件）可能存在的 Block
将对应 Block 加载内存，遍历 Block 中的 Entry，通过后缀（Suffix）判断是否存在指定 Term
存在则通过 Entry 的 TermStat 数据中各个文件的 FP 获取 Posting 数据
如果需要获取 Term 对应的所有 DocId 则直接遍历 TermFreqs，如果获取指定 DocId 数据则通过 SkipData 快速跳转


# pdf books
- http://liangck.xyz/books/Annotated-Lucene%E6%BA%90%E7%A0%81%E5%89%96%E6%9E%90%E4%B8%AD%E6%96%87%E7%89%88.pdf

