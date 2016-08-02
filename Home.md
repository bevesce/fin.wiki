# Filter & Group

```python
from finanse import Transactions

transactions = Transactions("""
2015-12-01 entertainment 10€
2016-01-01 food(lemons) 10zł
2016-01-01 food(cherries) 20€
2016-02-02 food(spiders) 10€
""")
```

## Filter query

You can filter transactions using `filter` method. You can do this using predicate function or using simple query language. Basic query expression can be either a tag or have this structure:

```
<argument: keyword or tag> <operator> <value>
```

There are three keywords: `date`, `money` and `currency` and nine operators: `<`, `<=`, `=`, `!=`, `>=`, `=`, `^=`, `*=`, `$=`. Not every operator works with every keyword.

Filtering by tag simply gives all transactions with given tag:

```
>>> print(transactions.filter('entertainment'))
2015-12-01 entertainment 10,00 €
```

Using a tag as an argument actually queries this tags parameter:

```
>>> print(transactions.filter('food = cherries'))
2016-01-01 food(cherries) 20,00 €
```

Operators `<`, `<=`, `=`, `!=`, `>=`, `=` work as you can expect. `^=` matches transactions with argument that starts with given value:
```
>>> print(transactions.filter('food ^= lem'))
2016-01-01 food(lemons) 10,00 zł
```

`*=` matches transactions with argument that contains given value:
```
>>> print(transactions.filter('food *= r'))
2016-01-01 food(cherries) 20,00 €
2016-02-02 food(spiders) 10,00 €
```

and finally `$=` matches transactions with argument that ends with value:
```
>>> print(transactions.filter('food $= ders'))
2016-02-02 food(spiders) 10,00 €
```

As you can expect `date` keyword queries transactions date, `money` queries amount of money and `currency` queries currencies used in the transaction.

```
>>> print(transactions.filter('date = 2016-01-01'))
2016-01-01 food(lemons) 10,00 zł
2016-01-01 food(cherries) 20,00 €

>>> print(transactions.filter('money >= 20€'))
2016-01-01 food(cherries) 20,00 €

>>> print(transactions.filter('currency = zł'))
2016-01-01 food(lemons) 10,00 zł
```

You can combine basic search expressions using logical operators: `and`, `or`, `not` and parentheses: `()`.
```
>>> print(transactions.filter('food and money = 10€'))
2016-02-02 food(spiders) 10,00 €

>>> print(transactions.filter('food = lemons or food = cherries'))
2016-01-01 food(lemons) 10,00 zł
2016-01-01 food(cherries) 10,00 €

>>> print(transactions.filter('not food'))
2015-12-01 entertainment 10,00 €

>>> print(transactions.filter('not (food and money = 10€)'))
2015-12-01 entertainment 10,00 €
2016-01-01 food(lemons) 10,00 zł
2016-01-01 food(cherries) 20,00 €
```


## Group keywords

You can group transactions using `group` method. It works similary to `groupby` from `itertools`. To group you can use function that returns a *key*, but you can also use one of the keywords:

- **year**
```
>>> print(transactions.group('year'))
2015:
  2015-12-01 entertainment 10,00 €
2016:
  2016-01-01 food(lemons) 10,00 zł
  2016-01-01 food(cherries) 20,00 €
  2016-02-02 food(spiders) 10,00 €
```

- **month** - as in January, February, etc. - group using this keyword when you want to know how much have you spent in given month across the years
```
>>> print(transactions.group('month'))
01:
  2016-01-01 food(lemons) 10,00 zł
  2016-01-01 food(cherries) 20,00 €
02:
  2016-02-02 food(spiders) 10,00 €
12:
  2015-12-01 entertainment 10,00 €
```

- **day** - as in 30th, 31st
```
>>> print(transactions.group('day'))
01:
  2015-12-01 entertainment 10,00 €
  2016-01-01 food(lemons) 10,00 zł
  2016-01-01 food(cherries) 20,00 €
02:
  2016-02-02 food(spiders) 10,00 €
```

- **weekday**
```
>>> print(transactions.group('weekday'))
Friday:
  2016-01-01 food(lemons) 10,00 zł
  2016-01-01 food(cherries) 20,00 €
Tuesday:
  2015-12-01 entertainment 10,00 €
  2016-02-02 food(spiders) 10,00 €
```

- **year-month** - as in January 2016, February 2016, so the keys have values like `2016-01` or `2016-02`, use this if you want to look at your monthly expenses
```
>>> print(transactions.group('year-month'))
2015-12:
  2015-12-01 entertainment 10,00 €
2016-01:
  2016-01-01 food(lemons) 10,00 zł
  2016-01-01 food(cherries) 20,00 €
2016-02:
  2016-02-02 food(spiders) 10,00 €
```

- **year-month-day**
```
>>> print(transactions.group('year-month-day'))
2015-12-01:
  2015-12-01 entertainment 10,00 €
2016-01-01:
  2016-01-01 food(lemons) 10,00 zł
  2016-01-01 food(cherries) 20,00 €
2016-02-02:
  2016-02-02 food(spiders) 10,00 €
```

- **date** is an alias for *year-month-day*
- you can also group already grouped transactions
```
>>> print(transactions.group('year').group('month'))
2015:
  12:
    2015-12-01 entertainment 10,00 €
2016:
  01:
    2016-01-01 food(lemons) 10,00 zł
    2016-01-01 food(cherries) 20,00 €
  02:
    2016-02-02 food(spiders) 10,00 €
```