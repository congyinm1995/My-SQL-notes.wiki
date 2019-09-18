610. Triangle Judgement


**case when and if both work**


select x,y,z,if(x + y > z and x + z > y and z + y >x , 'Yes' ,'No') triangle
from triangle

select x,y,z,(case when x + y > z and x + z > y and z + y >x then 'Yes' else 'No' end) triangle
from triangle



612. Shortest Distance in a Plane--medium

1.function sqrt((x1-x2)^2+(y1-y2)^2) =length
2.In order to get this function, we have to join 2 tables and then 4 columns will be presented.
3.In the join, we have to eliminate the situation that two points are **equal!** to remove the equal points, one of x and y should be different. p1.x <> p2.x or p1.y <> p2.y
4.lastly, don't forget round. Also should know how to calculate power and sqrt() in sql

**power(function,n) ---power(4,2)**
**sqrt(input)**

[MySQL POWER() Function](https://www.w3schools.com/sql/func_mysql_power.asp)
[MySQL SQRT() Function](https://www.w3schools.com/sql/func_mysql_sqrt.asp)


select 
min(round(sqrt(power((p1.x-p2.x),2) +power((p1.y-p2.y),2)),2)) as shortest
from point_2d p1
join point_2d p2
on p1.x <> p2.x or p1.y <> p2.y


613. Shortest Distance in a Line

similar to 612 

one note-- how to use abs()

[MySQL ABS() Function](https://www.w3schools.com/sql/func_mysql_abs.asp)


614. Second Degree Follower

**This one is awful and hard to pass the test case!**

1. case1---the records of follower and followee can be **repetitive!**  like B C B C twice
**---need to join distinct records**
2. case2---the letter of followee and follower can be different... lower case or uppercase..
**can only left join on follower =followee and group by follower**.. awful
