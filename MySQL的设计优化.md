# 执行引擎的性能问题
1、执行计划缓存



# InnoDB的性能问题
1、行版本可见性的性能差，尤其是在大并发下<br>
   活跃事务id的数组需要逆序排序， 从活跃事务id的数组中进行二分法查找；<br>

   是否可以参考ORACLE的ITL机制？
   ITL是否引入一个新的问题：如果row一直没有被修改，而其所用的ITL一直被复用，当查询这个row时，是否要遍历UNDO中所有的ITL才能查询到？




# 资料
https://my.oschina.net/alchemystar/blog/1927425 <br>
https://yq.aliyun.com/articles/249258?spm=a2c4e.11163080.searchblog.58.3ecf2ec1EUi2Fk <br>
https://yq.aliyun.com/articles/37371?spm=a2c4e.11163080.searchblog.19.5e8b2ec1U0Scav