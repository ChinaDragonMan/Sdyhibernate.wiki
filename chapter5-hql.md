```
1.Hibernate面向对象查询HQL语句
   from子句
   select子句
   where子句
   order by子句
  分组函数+group by
  运算符表达式
  多表连接 inner join,left outer join,right outer join,full outer join
 ------------SQL示例1-----------  
   select e.id,e.ename,e.dept_id,d.dname,d.loc
   from emp e 
        inner join dept d on(e.dept_id=d.id)
==========HQL示例1============
    select e.id,e.ename,e.dept.id,d.dname,d.loc
    from Emp e
       inner join e.dept d
--------------SQL示例2---------------
select d.id,d.dname,d.loc,count(e.id)
from dept d
     left outer join emp e on(d.id=e.dept_id)
group by d.id
==========HQL示例2============
select d,count(e.id)
from dept d
   left outer join d.emps e
group by d.id
----------------------------------
  分页查询
    HQL语句可以写到hbm.xml文件中
    
2.一级缓存和二级缓存
	一级缓存 : Session级别的缓存,默认启用
	二级缓存 : SessionFactory级别的缓存,默认未启用.
	启用二级缓存方法:
	   (1)在hiberante.cfg.xml中指定二级缓存策略,默认使用EHCache
	   (2)引入EHCache的配置文件,从开发包的etc目录下寻找
	   (3)在hbm.xml的<class>元素下使用<cache>元素指定该类型对象采用二级缓存存储.
	启用查询缓存方法:
	    (1)在hiberante.cfg.xml中指定启用查询缓存
	         hibernate.cache.use_query_cache  true
	    (2)在执行query.list()方法之前,调用query.setCacheable(true).指定该查询启用查询缓存.
	 如何清除缓存中的对象
	    session.evict();
	    sessionFactory.evict();
	    sessionFactory.evictCollection();
3.批量更新,插入操作
     参考使用文档第13章批量操作
         
```         
         