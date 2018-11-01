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


