**显示数据： 先把数据库sql 理清楚，在去写其他**

**## Mysql**

**### group_concat(a,b...)**
用于### where 中 ### group by

### concat(a,b...) 中 a 或 b .. **不能为 null **，不然不显示结果。

解决方法：
  concat (ifnull(a,''),ifnull(b,'')....)

**### java**

void 函数，传参，参数类型为 int，double，string.. 等，参数不变。（因为 java 没有指针）

解决：传参改为 数组，或 对象 或 list

**int ** 类型比较 有时候 **==** 不能比较，因为是int类型 常量池的原因

**解决：== 改为 equals**

**Mysql**

### left join  使用 左关联 （相当于子查询，用于两个关联的表 或 多个）

### union 操作符用于合并两个或多个 SELECT 语句的结果集。

请注意，UNION 内部的 SELECT 语句必须拥有相同数量的列。列也必须拥有相似的数据类型。同时，每条 SELECT 语句中的列的顺序必须相同

### mysql 别名（别名可以放在 group by ，order by 后面）
SELECT a as  ar FROM d GROUP BY ar ORDER BY ar DESC

### JS 数组 
使用数组 push 时，需要一个新的 对象，不然数组同时改变

### mysql order by 指导排序  FIELD（type，3,2，1）
  FIELD
  type ： 字段名
  3，2,1： 指定顺序
  FIELD 紧贴 order by
### 百度文字识别
BASE64 在线转码时去掉了data:image/png;base64 微信小程序
### css加载会阻塞DOM树的解析渲染吗？
css加载不会阻塞DOM树的解析
css加载会阻塞DOM树的渲染
css加载会阻塞后面js语句的执行