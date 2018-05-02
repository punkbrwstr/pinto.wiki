These examples assume that the reader has downloaded a Pinto [release jar](/punkbrwstr/pinto/releases) and launched the interactive interpreter with the command ```java -jar pinto-iex.jar```.


At its most basic, Pinto can be used as a Reverse-Polish Notation calculator like an HP12C.  Entering floating point numbers will create columns with a constant values over time.  The ```eval``` function evaluates the expression and prints the resulting table.  ```eval``` defaults to a date range of just the current day.   
```
pinto> 1 1 eval
╔════════════╤═════╤═════╗
║ Date       │ 1.0 │ 1.0 ║
╠════════════╪═════╪═════╣
║ 2018-05-02 │ 1   │ 1   ║
╚════════════╧═════╧═════╝
```

Operators like ```+``` come after their operands.  In this case ```+``` removes both columns from the table and adds a column with the resulting sum.
```
pinto> 1 1 + eval
╔════════════╤═══════════╗
║ Date       │ 1.0 1.0 + ║
╠════════════╪═══════════╣
║ 2018-05-02 │ 2         ║
╚════════════╧═══════════╝
```

Pinto expressions can be evaluated over any range of dates.  We specify the range over which we want the ```eval``` function to evaluate the table by adding date arguments before it.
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

Adding an indexer (denoted by square braces ```[]```) allows us to select which columns we want the operator to operate on.  There are a variety of ways to index the columns, but the basic one is Python-style ordinal ranges ```[``` *start index inclusive*```:```*end index exclusive*```]```.  Because the columns are orginized in a stack, the zeroth column is the most recently entered, or rightmost, column.
```
pinto> 1 2 3 4 [0:2] + eval
╔════════════╤═════╤═════╤═══════════╗
║ Date       │ 1.0 │ 2.0 │ 3.0 4.0 + ║
╠════════════╪═════╪═════╪═══════════╣
║ 2018-05-02 │ 1   │ 2   │ 7         ║
╚════════════╧═════╧═════╧═══════════╝
```

Indexers can include modifiers that allow additional functionality.  Adding the copy modifier ```&```  causes the indexer to pass copies of the indexed columns to the following function, leaving intact copies of the originals.
```
pinto> 1 2 3 4 [0:2&] + eval
╔════════════╤═════╤═════╤═════╤═════╤═══════════╗
║ Date       │ 1.0 │ 2.0 │ 3.0 │ 4.0 │ 3.0 4.0 + ║
╠════════════╪═════╪═════╪═════╪═════╪═══════════╣
║ 2018-05-02 │ 1   │ 2   │ 3   │ 4   │ 7         ║
╚════════════╧═════╧═════╧═════╧═════╧═══════════╝
```

The repeat ```+``` modifier causes the indexer to repeated select columns until it no longer has enough columns.  Each indexed set of columns is operated on independently by the next function.
```
pinto> 1 2 3 4 [0:2+] + eval
╔════════════╤═══════════╤═══════════╗
║ Date       │ 1.0 2.0 + │ 3.0 4.0 + ║
╠════════════╪═══════════╪═══════════╣
║ 2018-05-02 │ 3         │ 7         ║
╚════════════╧═══════════╧═══════════╝
```

