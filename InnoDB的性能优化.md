# 问题
1、行版本可见性的性能差，尤其是在大并发下：
   活跃事务id的数组需要逆序排序， 从活跃事务id的数组中进行二分法查找；
   是否可以参考ORACLE的ITL机制？




# 资料
https://my.oschina.net/alchemystar/blog/1927425