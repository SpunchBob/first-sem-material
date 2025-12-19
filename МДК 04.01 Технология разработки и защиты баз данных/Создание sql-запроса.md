База данных: книга-торговой компании. 
Все ключевые поля имеют тип char(3). 

**Таблица titles**

В поле type таблицы titles могу хранится значения: Бизнес, Биография, Популярная-компьютерная литература и история. 

pub_id - внешний ключ. sales - общее количество проданных экземпляров. pub_date - дата публикации. 
contract - подписан или не подписан контракт с автором книги (boolean). 

**Таблица title-authors**

au_order - это порядок следования авторов.
royalty_share - доля автора в общем гонораре (decimal).

**Таблица royalties - данные о проценте отчисления от продажи книг в виде авторского гонорара.** 

advance - предоплата.
royalty_rate - доля общего дохода с продаж книги (decimal(5.2))

*Задание 1*: написать скрипт создания таблиц titles (первые четыре поля), в котором необходимо установить связь с таблицей publishers, считая, что таблица publishers уже создана.

Решение:

``` SQL
CREATE TABLE "titles"
(
title_id char(3) primary key,
title_name varchar(30) not null,
type varchar(30) not null,
pub_id varchar(3),
constraint key_from_publisher foreign key (pub_id)
references publishers(pub_id)
);
```

*Задание 2*: Вывести название книги для которых контракт пока не подписан.

Решение:

``` SQL
SELECT "title_name" FROM "titles" WHERE "contract" is false;
SELECT "title_name" FROM "titles" WHERE "contract" = false;
```

*Задание 3*: Вывести название книг биографий, которые продаются дешевле 20$.

Решение: 

```SQL
SELECT "titles_name", "price" FROM "titles" 
WHERE type = "biograph" and price < 20;
```

*Задание 4*: Вывести идентификаторы книг вместе с ценой, и ценой сниженной на 10%, используя для столбца соответствующий псевдоним.

Псевдоним (elias) - это функции языка, предназначенная для временного присвоения новых имен для таблиц и столбцов в базе данных.

Решение:

```SQL
SELECT "title_id", 
		"price", 
		("price" - "price" * 0.1) AS "price_procents" 
	FROM "titles";
```

*Задание 5*: Вывести идентификаторы книг, которые являются биографиями в порядке убывания дохода от продажи (количество проданных копий * цена).

Решение:

```SQL
SELECT "title_id", "type", ("sales" * "price") as "profit" FROM "titles"
WHERE "type" = "biography"
ORDER BY "sales" * "price" DESC;
```

*Задание 6*: Вывести идентификаторы авторов, напротив каждого указать то количество книг, которое он написал - в том числе в со авторстве.

Решение: 

```SQL
SELECT "au_id", COUNT(*) AS "num_books" FROM "title_authors";
GROUP BY "au_id";
```

*Задание 7*: Вывести для издательств P03 и P04 общий объем продаж выпущенных книг с разбивкой по типам. Учесть только те книги, итоговый объем продаж которых превышает 10000 копий, при средней цене одной копии менее 20$.

Очередность с которой СУБД применяет приложения where, group by и hanving следующая:

WHERE - фильтрует строки, которые являются результатом предложений FROM и JOIN.
GROUP BY - группирует выход предложения в WHERE.
HAVING - фильтрует строки сгруппированного результата.

```SQL
SELECT "pub_id", 
		"type", 
		SUM("sales") AS "all_sales", 
		AVERAGE("price") as "average_price",
		"price" FROM "titles"
WHERE "pub_id" = "P03" or "pub_id" = "P04";
GROUP BY "type";
HAVING SUM("sales") < 20 AND AVERAGE("price") > 10000;
```

*Задание 8*: Вывести авторов, которые написали в том числе в со авторстве не менее трех книг. 

```SQL
SELECT "au_id", COUNT(*) AS "num_books" FROM "title_authors";
GROUP BY "au_id";
HAVING COUNT(*) >= 3;
```

Метасимвольные операторы:

% - строка будет состоять из неограниченного количества символов
_ - соответствует любому одному символу


