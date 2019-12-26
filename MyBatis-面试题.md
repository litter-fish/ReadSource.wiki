1. MyBatis 的缓存

2. Mybatis 的插件运行原理，以及如何编写一个插件

3. Mybatis 动态 sql 是做什么的？都有哪些动态 sql？能简述一下动态 sql 的执行原理不

4. #{}和${}的区别

5. Mybatis 延迟加载的实现原理

6. MyBatis的接口绑定,有几种实现方式,分别是怎么实现的?

7. MyBatis实现一对一有几种方式?具体怎么操作的

8. MyBatis实现一对多有几种方式,怎么操作的

9. 解决 N+1 查询问题的方法。
    使用存储过程返回多个结果集，或一次性执行多个语句，每个语句返回一个结果集。
    例：存储过程执行下面的查询并返回两个结果集。第一个结果集会返回博客（Blog）的结果，第二个则返回作者（Author）的结果
   
```
SELECT * FROM BLOG WHERE ID = #{id}
SELECT * FROM AUTHOR WHERE ID = #{id}
```
在映射语句中，必须通过 resultSets 属性为每个结果集指定一个名字，多个名字使用逗号隔开。
 
```
<select id="selectBlog" resultSets="blogs,authors" resultMap="blogResult" statementType="CALLABLE">
  {call getBlogsAndAuthors(#{id,jdbcType=INTEGER,mode=IN})}
</select>

<resultMap id="blogResult" type="Blog">
  <id property="id" column="id" />
  <result property="title" column="title"/>
  <association property="author" javaType="Author" resultSet="authors" column="author_id" foreignColumn="id">
    <id property="id" column="id"/>
    <result property="username" column="username"/>
    <result property="password" column="password"/>
    <result property="email" column="email"/>
    <result property="bio" column="bio"/>
  </association></resultMap>
```