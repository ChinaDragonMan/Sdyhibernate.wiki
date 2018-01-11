```
1.-------MyEclipse添加Hibernate框架--------
   (1)在MyEclipse database explore中配置数据库连接
   (2)创建一个web project
   (3)点工程右键,选择MyEclipse-->Add Hibernate
   		根据向导提示选择Hiberante版本,jar包引入方式等
   		根据向导提示依次点击下一步.
   提示:该步骤操作完毕后工程已经添加了jar包,
        hibernate.cfg.xml和HibernateSessionFactory
   ----------------根据table创建hbm.xml-----------------
   (4)回到MyEclipse database explore界面,选中表右键,
   选择hibernate reverse 项.根据提示选择工程名,
   包路径,选中生成hbm.xml,pojo和dao等多选框.
   然后下一步,选择Hibernate Types和主键的管理策略,
   单击完成.
   -------------------根据hbm.xml创建table---------------------
   在hibernate.cfg.xml中添加以下<property>
   <property name="hbm2ddl.auto">update</property>
2.延迟加载
   (1) 延迟加载指的是需要使用数据时,采取发送SQL语句查询数据库.
   (2)get和load区别
       get():没有使用延迟加载.返回的是一个DUser对象
       load():使用了延迟加载.返回的是一个DUser的代理对象
   (3)与延迟加载相关的操作
  		a. 在hbm.xml中可以通过<class>元素的lazy属性控制是否启用延迟加载机制
  		  默认lazy="true"启用.
        b.可以使用Hibernate.initialize(user);将user对象立刻加载
        c.使用一些没有延迟加载机制的方法,例如get等
 3.映射文件使用的Hibernate类型
 	*(1)映射Java基本类型及其封装类
 		整数: byte, short, integer, long, 
     浮点数: float, double, 
     字符型: character, 
     布尔型: boolean, yes_no, true_false 
    *(2)映射字符串  java.lang.String
    	string 
    *(3)映射日期和时间 java.util.Date或java.sql.Date
       date, time, timestamp
    (4)映射日期  java.util.Calendar
       calendar, calendar_date 
    (5)映射大数值 BigDecimal或BigInteger
      big_decimal, big_integer 
    (6)映射 JDBC 类 java.sql.Clob 和 java.sql.Blob
        clob, blob
4.Hibernate主键管理策略
    (1)内置管理策略
    	a. increment
    		用于为long, short或者int类型生成唯一标识.
    		执行时会先select max(id) from table,再执行insert into
    	b. identity
    		用于为long, short或者int类型生成唯一标识.
    		适用DB2,MySQL, MS SQL Server, Sybase等提供了自增功能的字段.
    	c. native
    	  根据底层数据库的能力选择identity, sequence 或者hilo中的一个
    	d. sequence
    	  适用于支持序列的数据库,例如Oracle
    	e. uuid
    	  适用于主键类型为String的.varchar(32)
    	  采取UUID算法生成字符串类型的标识符。
    	   UUID被编码为一个32位16进制数字的字符串。
    	f. assigned
    	让应用程序在save()之前为对象指定一个主键值.
     这是<generator>元素没有指定时的默认生成策略。
        g. hilo,seqhilo
     采用高/低位算法生成一个int,long,short主键值
        h. foreign 
       使用另外一个相关联的对象的标识符。
       通常和<one-to-one>联合起来使用。 
    (2)自定义管理策略
         a. 编写主键生成器类,实现IdentifierGenerator接口
         b.使用格式为<generator class="db.key.MyGeneratorKey" />
5.联合主键映射
	create table person(
		firstname varchar(10),
		lastname varchar(10),
		sex varchar(2),
		age int,
		birth date);
--------添加主键---------
	alter table person
	add primary key(firstname,lastname);
6.组成(组合)关系映射
   基于组件重复利用思想.在hbm.xml中使用<component>元素定义
7.练习
 有一个表,表结构如下,实现添加和查询
    firstname(PRI)
    lastname(PRI)
    sex
    homestreet
    homephone
    homezipcode
    companystreet
    companyphone
    companyzipcode








```