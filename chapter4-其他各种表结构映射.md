```
1.----------多对多映射--------------
----Category.hbm.xml
  <set name="pros" table="d_category_product" cascade="all" inverse="false">
        <key column="cat_id"></key>
        <many-to-many class="Product" column="product_id"></many-to-many>
 </set>
----Product.hbm.xml
<set name="cats" table="d_category_product">
      <key column="product_id"></key>
      <many-to-many class="Category" column="cat_id"></many-to-many>
</set>
 2.多对多映射的基本操作,参见示例TestCategoryDAO.java.
 3.-----------继承映射-----------
   (1) d_product(父表)-->d_book(子表)
        d_product(父表)-->d_car(子表)
    
    <joined-subclass name="Book" table="d_book">
	    <key column="id"></key>
	    <property name="author" type="string"></property>
	</joined-subclass>
	
   (2) 子表book  : id,name,price,author,publish
       子表car :   id,name,price,color,type
 
  <union-subclass name="MyBook" table="book">
 	<property name="author" type="string"></property>
  </union-subclass>
    注意:native,indentity等主键策略不支持.
     (3) Animal表 : id,type,cname,dname
  <!-- 标识字段,用于区分 -->
  <discriminator column="type" type="string"></discriminator>
 <!-- 定义Cat类的映射 -->
  <subclass name="Cat" discriminator-value="CAT">
  </subclass>
  <!-- 定义Dog类的映射 -->
  <subclass name="Dog" discriminator-value="DOG">
  </subclass>
 ==========将当当的DB进行映射=================
 d_order--->d_item : 一对多/多对一
 d_product--->d_book : 继承(第一种)
 d_category,d_category,d_product : 多对多
 d_user,d_receive_address:组件映射,一对多
 
 下次课给参考答案.
 
 
 


```