有三张表：
1. 学生表   id,学号，姓名
2. 课程表   id,编号，课程名称
3. 成绩表   id, 学生ID，课程ID，成绩

一：left join 与inner join 
连接原则：

结果不一样：
   原因：有的课程无学生选择时

`select s.NAME,c.NAME, sc.SCORE 
from boot.tb_course c 
left join boot.tb_score sc on c.ID = sc.C_ID 
left join boot.tb_studuct s on s.ID = sc.S_ID 
order by sc.SCORE desc;`

`select s.NAME,c.NAME, sc.SCORE 
from boot.tb_score sc 
left join boot.tb_course c on c.ID = sc.C_ID 
left join boot.tb_studuct s on s.ID = sc.S_ID 
order by sc.SCORE desc;`