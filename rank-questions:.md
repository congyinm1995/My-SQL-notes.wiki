
178. Rank Scores

**general rule**

left join 
on condition **lower than and count(may distinct)**

or use my sql server 

DENSE_RANK() OVER (keep the same rank)

select player_id,event_date,sum(games_played) over(partition by player_id order by event_date asc) as games_played_so_far
from Activity



datediff(event_date,first_day) (should put the latter date before the previous date)

**cannot use limit in subquery!!!**


union all the union !!!

count(null) ==0
sum(null) =0 
average ignore

case when else

pow(,2)
sqrt
round()