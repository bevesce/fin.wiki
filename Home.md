## Filter query

- and, or, not
- ()
- keywords: date, money, currency
- tags
- tags parameters
- <, <=, =, !=, >=, =, ^=, *=, $=

## Group keywords

```python
from finanse import Transactions

transactions = Transactions("""
2015-12-01 entertainment 10€
2016-01-01 food(lemons) 10€
2016-01-01 food(cherries) 10€
2016-02-02 food(spiders) 10€
""")
```
- **year**
```
>>> print(transactions.group('year'))
2015:
  2015-12-01 entertainment 10,00 €
2016:
  2016-01-01 food(lemons) 10,00 €
  2016-01-01 food(cherries) 10,00 €
  2016-02-02 food(spiders) 10,00 €
```

- **month** - as in January, February, etc. - group using this keyword when you want to know how much have you spent in given month across the years
```
>>> print(transactions.group('month'))
01:
  2016-01-01 food(lemons) 10,00 €
  2016-01-01 food(cherries) 10,00 €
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
  2016-01-01 food(lemons) 10,00 €
  2016-01-01 food(cherries) 10,00 €
02:
  2016-02-02 food(spiders) 10,00 €
```

- **weekday**
```
>>> print(transactions.group('weekday'))
Friday:
  2016-01-01 food(lemons) 10,00 €
  2016-01-01 food(cherries) 10,00 €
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
  2016-01-01 food(lemons) 10,00 €
  2016-01-01 food(cherries) 10,00 €
2016-02:
  2016-02-02 food(spiders) 10,00 €
```

- **year-month-day**
```
>>> print(transactions.group('year-month-day'))
2015-12-01:
  2015-12-01 entertainment 10,00 €
2016-01-01:
  2016-01-01 food(lemons) 10,00 €
  2016-01-01 food(cherries) 10,00 €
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
    2016-01-01 food(lemons) 10,00 €
    2016-01-01 food(cherries) 10,00 €
  02:
    2016-02-02 food(spiders) 10,00 €
```