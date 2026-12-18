# Домашнее задание к занятию "`Индексы`" - `Сухотин Григорий`

---

### Задание 1
Напишите запрос к учебной базе данных, который вернёт процентное отношение общего размера всех индексов к общему размеру всех таблиц.


```
SELECT SUM(INDEX_LENGTH)/SUM(DATA_LENGTH) * 100 AS index_percent FROM INFORMATION_SCHEMA.TABLES;
```

![Процент индексов](https://github.com/grigarazH/12-01-hw/blob/12-05-hw/img/hw-12-05-1.png)

###  Задание 2
Выполните explain analyze следующего запроса:

```
select distinct concat(c.last_name, ' ', c.first_name), sum(p.amount) over (partition by c.customer_id, f.title)
from payment p, rental r, customer c, inventory i, film f
where date(p.payment_date) = '2005-07-30' and p.payment_date = r.rental_date and r.customer_id = c.customer_id and i.inventory_id = r.inventory_id
```

* перечислите узкие места;
* оптимизируйте запрос: внесите корректировки по использованию операторов, при необходимости добавьте индексы.

![Explain Analyze](https://github.com/grigarazH/12-01-hw/blob/12-05-hw/img/hw-12-05-1.png) 

Узкие места:
* отсутствие инекса на payment_date

Оптимизация запроса:

```
CREATE INDEX idx_payment_payment_date 
ON payment((cast(payment_date as date)));

EXPLAIN ANALYZE select distinct concat(c.last_name, ' ', c.first_name), sum(p.amount) over (partition by c.customer_id, f.title)
from payment p, rental r, customer c, inventory i, film f
where date(p.payment_date) = '2005-07-30' and p.payment_date = r.rental_date and r.customer_id = c.customer_id and i.inventory_id = r.inventory_id;
```

![explain analyze после оптимизации](https://github.com/grigarazH/12-01-hw/blob/12-05-hw/img/hw-12-05-3.png)
