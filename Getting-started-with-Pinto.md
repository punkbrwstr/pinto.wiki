These examples assume that the reader has downloaded a Pinto [release jar](/punkbrwstr/pinto/releases) and have launched the interpreter (```java -jar extras.jar```).


The most basic usage of Pinto is as a Reverse-Polish Notation calculator like an HP12C.  Entering floating point numbers will create columns in the table with a constant values over time.  The ```eval``` function evaluates the expression and prints the resulting table.  It defaults to a date range of just the current day.   
```
pinto> 1 1 eval
╔════════════╤═════╤═════╗
║ Date       │ 1.0 │ 1.0 ║
╠════════════╪═════╪═════╣
║ 2018-05-02 │ 1   │ 1   ║
╚════════════╧═════╧═════╝
```

Operator functions like ```+``` come after their operands.  In this case ```+``` removes both columns from the table and adds a column with the resulting sum.
```
pinto> 1 1 + eval
╔════════════╤═══════════╗
║ Date       │ 1.0 1.0 + ║
╠════════════╪═══════════╣
║ 2018-05-02 │ 2         ║
╚════════════╧═══════════╝
```

Every Pinto expression can be evaluated over any range of dates.  We specify the range over which we want the ```eval``` function to evaluate the table by adding date arguments before it.
```
pinto> 1 1 + 2018-04-27 2018-05-01 eval
╔════════════╤═══════════╗
║ Date       │ 1.0 1.0 + ║
╠════════════╪═══════════╣
║ 2018-04-27 │ 2         ║
╟────────────┼───────────╢
║ 2018-04-30 │ 2         ║
╟────────────┼───────────╢
║ 2018-05-01 │ 2         ║
╚════════════╧═══════════╝
```