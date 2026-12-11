# Домашнее задание к занятию "`Расширенные возможности SQL`" - `Сухотин Григорий`

---

### Задание 1

Одним запросом получите информацию о магазине, в котором обслуживается более 300 покупателей, и выведите в результат следующую информацию:

* фамилия и имя сотрудника из этого магазина;
* город нахождения магазина;
* количество пользователей, закреплённых в этом магазине.

```
SELECT 
	staff.first_name as staff_first_name,
	staff.last_name as staff_last_name,
	city.city as city,
	COUNT(*) as customer_count FROM customer
JOIN store
ON customer.store_id = store.store_id
JOIN staff
ON store.manager_staff_id = staff.staff_id
JOIN address
ON address.address_id = store.address_id
JOIN city 
ON city.city_id = address.city_id
GROUP BY customer.store_id
HAVING customer_count > 300;
```

Результат:
![Информация о магазине](https://github.com/grigarazH/12-01-hw/blob/12-04-hw/img/hw-12-04-1.png)

### Задание 2
Получите количество фильмов, продолжительность которых больше средней продолжительности всех фильмов.

```
SELECT COUNT(*) FROM film 
	WHERE length > (SELECT AVG(length) from film);
```

Результат:
![Количество фильмов дольше средней длины](https://github.com/grigarazH/12-01-hw/blob/12-04-hw/img/hw-12-04-2.png)

### Задание 3
Получите информацию, за какой месяц была получена наибольшая сумма платежей, и добавьте информацию по количеству аренд за этот месяц.

```
SELECT MONTH(payment_date) as payment_month, YEAR(payment_date) as payment_year
    SUM(amount) as payment_sum,
    COUNT(rental.rental_id) as rental_count
    FROM payment 
    LEFT JOIN rental 
    ON MONTH(payment_date) = MONTH(rental_date) AND YEAR(payment_date) = YEAR(rental_date)
    GROUP BY payment_month, payment_year
    ORDER BY payment_sum DESC 
    LIMIT 1;
```

Результат:
![Месяц с наибольшей суммой платежей](https://github.com/grigarazH/12-01-hw/blob/12-04-hw/img/hw-12-04-3.png)
