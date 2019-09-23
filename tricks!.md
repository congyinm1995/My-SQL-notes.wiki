1.null value

在join里面，先join 然后才执行where，即使是left join也没用，如果限定了第二张表的条件，前面的就自动没了
详情见 1098. Unpopular Books
如果想先对某个表进行操作的话，可以用   on  （单独对某一列进行限定）

时间函数  https://www.w3schools.com/sql/func_mysql_date_add.asp
真的看 w3school好吗


2.不要在选min的时候加什么where 条件，是先where再min的，同理可以推到having！所以不要乱限定条件

选第二大的日子就用这个
或者第n大的数字就用这个

SELECT user_id as seller_id, 
if(i.item_brand = u.favorite_brand, "yes", "no") as 2nd_item_fav_brand
from Users u left join 
    (SELECT o1.seller_id, o1.item_id, o1.order_date
    FROM Orders o1 JOIN Orders o2
    ON o1.seller_id = o2.seller_id AND o1.order_date > o2.order_date
    GROUP BY o1.seller_id, o1.order_date
    HAVING count(o1.order_id) = 1) t
ON u.user_id = t.seller_id
LEFT JOIN Items i
ON t.item_id = i.item_id
ORDER BY u.user_id;