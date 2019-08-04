# 执行引擎的性能问题
1、执行计划缓存



# InnoDB的性能问题
1、行版本可见性的性能差，尤其是在大并发下<br>
   活跃事务id的数组需要逆序排序， 从活跃事务id的数组中进行二分法查找；<br>

   是否可以参考ORACLE的ITL机制？ <br>
   RCR下，如果ITL被重用了，则需要把事务commit的SCN写入到row中。当查询时，如果ITL被重用了，先比较查询SCN和row中SCN，如果大于则直接读取，否则在UNDO中查找对应的版本数据。<br>
   PCR下，如果ITL被重用了，当查询SCN大于此PAGE所有的ITL的SCN时，直接读取数据，否则在UNDO中查找对应的版本数据。<br>

   疑问1：当ITL被重用时，即使获取最新的row，PCR也比RCR更大概率需要从UNDO中恢复事务信息和数据？

   疑问2：select from t as of timestamp where a = 1， 查询历史快照时，索引是怎么生效的？
         索引的page上都是最新的版本数据，如果根据最新版本的b+tree查找，可能找不到数据

   疑问3：scn是几个字节？ <br>
       SCN是一个6字节（48bit）的数字，其值为281,474,976,710,656（2^48） <br>
       Oracle在内部控制每秒增减的SCN不超过 16K，按照这样计算，这个数值可以使用大约544年

2、非key值修改时，不能In Place Update
   ORACLE在此场景只会发生行链接，迁移的工作比较小，但浪费存储空间


3、行锁和表锁
1）InnoDB通过内存维护，ORACLE通过ITL；
2）InnoDB的二级索引上有锁，ORACLE的二级索引上有锁吗？
3）死锁是怎么检测出来的？


4、ORACLE的hugepage作用是什么？

5、ORACLE undo
1）undo_retention控制事务提交后undo信息保留的时间

6、事务提交都做了些什么操作？
2）当事务提交后，回滚段事务表标记该事务为非活动。 目的是空间可以重用。
   疑问：回滚段事务表是什么，怎么标记？
3）当事务提交后，还需要清除ITL事务信息和锁定信息


6、块清除：ORACLE为什么需要块清除？
   块清除的数据有：行级锁、ITL信息（包括提交记录，scn等）
1）快速块清除（fast block cleanout）：如果提交时修改过的数据块仍然在buffer cache中，ORACLE可以立即清除ITL信息。 —— 疑问：怎么判断数据库不在buffer cache中？


2）延迟块清除（delayed block cleanout）：如果提交事务时，修改过的数据块已经被写回到数据文件上（或大量修改超过10%的部分），再次读出该数据块进行修改，显然成本过于高昂，ORACLE选择延迟清理，等到下一次访问该block时再来清理ITL锁定信息。 —— ORACLE通过延迟块清除来提高数据库的性能，加快提交操作。

7、PCR和RCR有什么区别？


# 资料
https://my.oschina.net/alchemystar/blog/1927425 <br>
https://yq.aliyun.com/articles/249258?spm=a2c4e.11163080.searchblog.58.3ecf2ec1EUi2Fk <br>
https://yq.aliyun.com/articles/37371?spm=a2c4e.11163080.searchblog.19.5e8b2ec1U0Scav