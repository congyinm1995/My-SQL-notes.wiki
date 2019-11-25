
178. Rank Scores

**general rule**

left join 
on condition **lower than and count(may distinct)**

or use my sql server 

DENSE_RANK() OVER (keep the same rank)

select player_id,event_date,sum(games_played) over(partition by player_id order by event_date asc) as games_played_so_far
from Activity

**where**

if we use where in join (even the left join), the where clause will take effect after joined or merged table and will remove the rows we needed if we don't pay attention to it.

datediff(event_date,first_day) (should put the latter date before the previous date)

**cannot use limit in subquery!!!**


union all the union !!!

count(null) ==0
**sum(null) !=0  nononon!!!!**
SUM can be used with numeric columns only. **Null values are ignored.** if only null nothing will return
**sum(null) actually returns nothing**
keep in mind

select a.book_id,name
from 
(select book_id,name 
from Books
where available_from < date_add('2019-06-23',interval -1 month)) a
left join 
(select book_id,quantity
 from Orders
 where dispatch_date > date_add('2019-06-23',interval -1 year)) b
 on a.book_id =b.book_id
group by a.book_id

having **ifnull(sum(b.quantity),0)** < 10


avg ignore ---- **use avg please!!!!**

case when else

pow(,2)
sqrt
round()



select
case when id % 2 = 0 then id - 1 
     when id % 2 != 0 and id != (Select max(id) from seat) then id + 1 
     else id end as id, student
from seat
order by id asc

% mod in sql
select max(id) from seat we can write sub query in case when



**date** 

date_format https://www.w3schools.com/sql/func_mysql_date_format.asp

**we can only use top 1 in mysql server**
**not limit**

select 
**top 1** person_name
from 
(select person_name,
sum(weight)over (order by turn) as sum_weight
from Queue) temp
where sum_weight<= 1000
order by sum_weight desc
