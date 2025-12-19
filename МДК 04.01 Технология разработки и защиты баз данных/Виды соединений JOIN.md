- `CROSS JOIN` - это перекрестное (декартово) произведение, используются всевозможные комбинации строк. 
- `INNER JOIN` - это внутренние соединение. Соединяются только те строки, где найдены совпадающие значения столбца.
- `LEFT (OUTER) JOIN` - это левое внешнее соединение. Включает в себя все строки из таблицы A (левая таблица) плюс совпадающие значение из B (правая таблица). Для строк из таблицы A, которым не найдено соответствие, значение `null` заносить в столбцы извлекаемые из таблицы B.
- `RIGHT (OUTER) JOIN` - это правое внешнее соединение. Является обратным соединением для `LEFT (OUTER) JOIN`, т.е. все строки из таблицы B (правой таблицы) представлены в соединении и дополнены совпадающими строками из таблицы A (левой таблицы).
- `FULL (OUTER) JOIN` - это полное внешнее соединение. Комбинация левого и правого соединения, т.е. присутствуют все строки из обеих таблиц. В не совпадающих строках значения столбцов заполняются значениями `null`.
- `UNION` - является обратным соединением по отношению к `INNER JOIN`, т.е. включает только те строки из таблиц, для которых не найдено совпадение. 

Пример: 

`Table A`

| ID_NUM | NAME    |
| ------ | ------- |
| 1334   | Иванов  |
| 1399   | Петров  |
| 1208   | Сидоров |

`Table B`

| NAME   | PHONE     |
| ------ | --------- |
| Иванов | 555-85-51 |
| Петров | 555-52-23 |
| Петров | 555--1191 |
| Крылов | 555-78-94 |

`A INNER JOIN B`

| ID_NUM | NAME   | PHONE     |
| ------ | ------ | --------- |
| 1334   | Иванов | 555-85-24 |
| 1399   | Петров | 555-52-23 |
| 1399   | Петров | 555--1191 |
`A LEFT OUTER JOIN B`

| ID_NUM | NAME    | PHONE     |
| ------ | ------- | --------- |
| 1334   | Иванов  | 555-85-24 |
| 1399   | Петров  | 555-52-23 |
| 1399   | Петров  | 555--1191 |
| 1208   | Сидоров | NULL      |
`A RIGHT OUTER JOIN B`

| ID_NUM | NAME   | PHONE     |
| ------ | ------ | --------- |
| 1334   | Иванов | 555-85-24 |
| 1399   | Петров | 555-52-23 |
| 1399   | Петров | 555--1191 |
| NULL   | Крылов | 555-78-94 |
`A FULL OUTER JOIN B`

| ID_NUM | NAME    | PHONE     |
| ------ | ------- | --------- |
| 1334   | Иванов  | 555-85-24 |
| 1399   | Петров  | 555-52-23 |
| 1399   | Петров  | 555--1191 |
| 1208   | Сидоров | NULL      |
| NULL   | Крылов  | 555-78-94 |
`A UNION JOIN B`

| 1208 | Сидоров | NULL      |
| ---- | ------- | --------- |
| NULL | Крылов  | 555-78-94 |
| 1208 | Сидоров | NULL      |
Задание 1: Отобразить список книг, которые написали все авторы, в том числе и в соавторстве.

```SQL
SELECT  "au_id",
		"au_fname", 
		"au_lname",
		"ta"."title_id" 
FROM "authors" a;
INNER JOIN "titles_authors" ta ON a.au_id = ta.au_id;
ORDER BY a.au_id ASC, ta.title_id ASC;
```

Задание 2: Найти авторов, живущих в одном городе с издателем. Вывести id автора и город.

```SQL
SELECT authors.au_id, authors.city FROM authors
INNER JOIN publishers ON authors.city = publishers.city
```

Задание 3: Отобразить список книг, опубликованных в штате Калифорния или вне крупных стран Северной Америки: Мексика, Канада, США. ID книги, название книги, штат и страну

```SQL
SELECT titles.title_id, 
		titles.title_name, 
		publishers.state,
		publishers.country
FROM titles
INNER JOIN publishers ON publishers.pub_id = titles.pub_id
WHERE publishers.state = "California" OR
	publishers.country NOT IN ("Mexica", "USA", "Canada");
```

Задание 4: Вывести авансы, выплаченные за книги биографии. Вывести id книги, название книги и авансы.

```SQL
SELECT titles.title_id, titles.title_name, royalties.advance FROM titles
INNER JOIN royalties ON royalties.title_id = titles.title_id
WHERE titles.type = "Biographical"
```

Задание 5: Отобразить имена авторов, названия всех книг, а также название издательств. 

```SQL
SELECT authors.au_fname, authors.au_lname titles.title_name, publishers.pub_name FROM authors
INNER JOIN titles_authors ON title_authors.au_id = authors.au_id
INNER JOIN titles ON titles.title_id = titles_authors.title_id
INNER JOIN publishers ON publishers.pub_id = titles.pub_id
ORDER BY authors.au_fname ASC, authors.au_lname ASC;
```

Задание 6: Отобразить всех авторов, которые живут в одном штате с автором с A04.

```SQL
SELECT a1.au_id, a1.au_fname, a1.au_lname, a1.state
FROM authors a1
INNER JOIN authors a2 ON a1.state = a2.state
WHERE a2.au_id = "A04"
```

Само объединение с использованием под запроса:

```SQL
SELECT au_id, au_fname,
	au_lname, state
FROM authors 
WHERE state IN 
	(SELECT state
	FROM authors
	WHERE au_id = "A04")
```

