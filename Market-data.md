Pinto was created for analyzing financial markets and the concept of a financial time series is built in to the syntax of the language.  

Market data with a Pinto expression is represented by a *market data literal* that includes ticker symbols and data fields enclosed within ```$``` signs.  The literal is formatted as ```$``` *tickers* ```:``` *fields* ```$```.

There are two market data providers that come with Pinto: Bloomberg and IEX.  The provider used by is determined by which jar file you use to launch Pinto (*pinto-iex.jar* or *pinto-bbg.jar*).  (Note: using data from the Bloomberg API requires a Bloomberg Professional subscription and Pinto must be run on the terminal.  IEX data is limited to five years history of US equities.)

Each provider has different standards for tickers and fields so the examples for each are different.  

### IEX Examples

To get closing prices for the stock cmg we evaluate its literal over a date range.
```
pinto> $cmg:close$ 2018-04-27 2018-05-01 eval
╔════════════╤═══════════╗
║ Date       │ cmg:CLOSE ║
╠════════════╪═══════════╣
║ 2018-04-27 │ 427.35    ║
╟────────────┼───────────╢
║ 2018-04-30 │ 423.33    ║
╟────────────┼───────────╢
║ 2018-05-01 │ 426.01    ║
╚════════════╧═══════════╝
```

Multiple tickers or fields are separated by commas.

```
pinto> $cmg,yum:open,close$ 2018-04-27 2018-05-01 eval
╔════════════╤══════════╤═══════════╤══════════╤═══════════╗
║ Date       │ cmg:OPEN │ cmg:CLOSE │ yum:OPEN │ yum:CLOSE ║
╠════════════╪══════════╪═══════════╪══════════╪═══════════╣
║ 2018-04-27 │ 420.28   │ 427.35    │ 86.66    │ 87.05     ║
╟────────────┼──────────┼───────────┼──────────┼───────────╢
║ 2018-04-30 │ 427.6    │ 423.33    │ 87.58    │ 87.1      ║
╟────────────┼──────────┼───────────┼──────────┼───────────╢
║ 2018-05-01 │ 423.29   │ 426.01    │ 87.11    │ 86.64     ║
╚════════════╧══════════╧═══════════╧══════════╧═══════════╝
```

Market data columns can be used to for more complex expressions.  The following code computes open to close returns for these two stocks:

```
pinto> $cmg,yum:open,close$ [:2+] ( roll / 1 -) 2018-04-27 2018-05-01 eval
╔════════════╤════════════════════════════╤════════════════════════════╗
║ Date       │ cmg:CLOSE cmg:OPEN / 1.0 - │ yum:CLOSE yum:OPEN / 1.0 - ║
╠════════════╪════════════════════════════╪════════════════════════════╣
║ 2018-04-27 │ 0.017                      │ 0.005                      ║
╟────────────┼────────────────────────────┼────────────────────────────╢
║ 2018-04-30 │ -0.01                      │ -0.005                     ║
╟────────────┼────────────────────────────┼────────────────────────────╢
║ 2018-05-01 │ 0.006                      │ -0.005                     ║
╚════════════╧════════════════════════════╧════════════════════════════╝
```

### Bloomberg Examples

Using Bloomberg ticker and field codes the previous examples look like:

```
pinto> $cmg equity:PX_LAST$ 2018-04-27 2018-05-01 eval
╔════════════╤════════════════════╗
║ Date       │ cmg equity:PX_LAST ║
╠════════════╪════════════════════╣
║ 2018-04-27 │ 427.35             ║
╟────────────┼────────────────────╢
║ 2018-04-30 │ 423.33             ║
╟────────────┼────────────────────╢
║ 2018-05-01 │ 426.01             ║
╚════════════╧════════════════════╝

pinto> $cmg equity,yum equity:OPEN,PX_LAST$ 2018-04-27 2018-05-01 eval
╔════════════╤═════════════════╤════════════════════╤═════════════════╤════════════════════╗
║ Date       │ cmg equity:OPEN │ cmg equity:PX_LAST │ yum equity:OPEN │ yum equity:PX_LAST ║
╠════════════╪═════════════════╪════════════════════╪═════════════════╪════════════════════╣
║ 2018-04-27 │ 420.28          │ 427.35             │ 86.66           │ 87.05              ║
╟────────────┼─────────────────┼────────────────────┼─────────────────┼────────────────────╢
║ 2018-04-30 │ 427.6           │ 423.33             │ 87.58           │ 87.1               ║
╟────────────┼─────────────────┼────────────────────┼─────────────────┼────────────────────╢
║ 2018-05-01 │ 423.29          │ 426.01             │ 87.11           │ 86.64              ║
╚════════════╧═════════════════╧════════════════════╧═════════════════╧════════════════════╝

pinto> $cmg equity,yum equity:OPEN,PX_LAST$ [:2+] ( roll / 1 -) 2018-04-27 2018-05-01 eval
╔════════════╤════════════════════════════════════════════╤════════════════════════════════════════════╗
║ Date       │ cmg equity:PX_LAST cmg equity:OPEN / 1.0 - │ yum equity:PX_LAST yum equity:OPEN / 1.0 - ║
╠════════════╪════════════════════════════════════════════╪════════════════════════════════════════════╣
║ 2018-04-27 │ 0.017                                      │ 0.005                                      ║
╟────────────┼────────────────────────────────────────────┼────────────────────────────────────────────╢
║ 2018-04-30 │ -0.01                                      │ -0.005                                     ║
╟────────────┼────────────────────────────────────────────┼────────────────────────────────────────────╢
║ 2018-05-01 │ 0.006                                      │ -0.005                                     ║
╚════════════╧════════════════════════════════════════════╧════════════════════════════════════════════╝
```