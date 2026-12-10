# Домашнее задание к занятию "`Операции с данными в SQL`" - `Сухотин Григорий`

---

### Задание 1

Получите уникальные названия районов из таблицы с адресами, которые начинаются на “K” и заканчиваются на “a” и не содержат пробелов.

```
SELECT DISTINCT district  
    FROM addresses
    WHERE district LIKE 'K%a' AND district NOT LIKE '% %';
```

Скриншот:
![Уникальные районы](https://github.com/grigarazH/12-01-hw/blob/12-03-hw/img/hw-12-03-1.png)

### Задание 2

Получите из таблицы платежей за прокат фильмов информацию по платежам, которые выполнялись в промежуток с 15 июня 2005 года по 18 июня 2005 года включительно и стоимость которых превышает 10.00.

```
SELECT * 
	FROM payment
	WHERE (payment_date BETWEEN '2005-06-15 00:00:00' AND '2005-06-18 23:59:59') AND amount > 10.0;
```

Скриншот
![Платежи](https://github.com/grigarazH/12-01-hw/blob/12-03-hw/img/hw-12-03-2.png)

### Задание 3

Получите последние пять аренд фильмов.

```
SELECT *
	FROM rental
	ORDER BY rental_date DESC
	LIMIT 5;
```

Скриншот
![Аренда фильмов](https://github.com/grigarazH/12-01-hw/blob/12-03-hw/img/hw-12-03-3.png)

### Задание 4

Одним запросом получите активных покупателей, имена которых Kelly или Willie.

Сформируйте вывод в результат таким образом:

* все буквы в фамилии и имени из верхнего регистра переведите в нижний регистр,
* замените буквы 'll' в именах на 'pp'.

```
SELECT customer_id, store_id, REPLACE(LOWER(first_name), 'll', 'pp') AS first_name, LOWER(last_name) AS last_name, email, address_id, active, create_date, last_update
	FROM customer
	WHERE active AND first_name = 'KELLY' OR first_name = 'WILLIE';
```

![Активные покупатели](https://github.com/grigarazH/12-01-hw/blob/12-03-hw/img/hw-12-03-4.png)
