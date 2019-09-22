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


https://www.tutorialspoint.com/How-can-we-extract-the-Year-and-Month-from-a-date-in-MySQL

615. Average Salary: Departments VS Company hard

**supplement material**
**date_format()**

[MySQL DATE_FORMAT() Function](https://www.w3schools.com/sql/func_mysql_date_format.asp)

[How can we extract the Year and Month from a date in MySQL?](https://www.tutorialspoint.com/How-can-we-extract-the-Year-and-Month-from-a-date-in-MySQL)

1.step1 calculate the average salary of different department in different month
join salary and employee table first and then group by 
2.step2 calculate the average salary of different month 
3.compare 

select 

t1.month as pay_month,t1.department_id,

case when t1.avg_salary > t2.avg_salary then 'higher' 

when t1.avg_salary = t2.avg_salary then 'same'

else 'lower' end as comparison 

from 

(select

employee.department_id,avg(salary.amount) as avg_salary,date_format(pay_date,'%Y-%m') as month

from employee

join 

salary

on salary.employee_id=employee.employee_id

group by department_id,date_format(pay_date,'%Y-%m')) t1

join 

(select 

 date_format(pay_date,'%Y-%m') as month,avg(amount) as avg_salary

from salary 

group by  date_format(pay_date,'%Y-%m') ) t2

on t1.month =t2.month


1084. Sales Analysis III

not between and ---不是在between和and里面的，一种用法

**另外一个方式 code比较简洁**

最大最小直接搞出来了

select a.product_id, product_name
from Sales a
join Product b
on a.product_id = b.product_id
group by a.product_id
**having max(sale_date)** <= '2019-03-31'
  **and min(sale_date)** >= '2019-01-01'


1097. Game Play Analysis V




**1. union**
**2. select ' ' as**
**3.left join using !**



select spend_date,platform,ifnull(sum(amount),0) as total_amount,
count(user_id) as total_users
from
**(select distinct spend_date,'mobile' as platform from Spending**
**union**
**select distinct spend_date,'desktop' as platform from Spending**
**union**
**select distinct spend_date,'both' as platform from Spending) t1**
left join 
(select 
user_id,spend_date,
(case when count(platform) != 2 then platform else 'both' end) as platform,
sum(amount) as amount
from Spending
group by spend_date,user_id ) t2
**using (spend_date,platform)**
group by spend_date,platform