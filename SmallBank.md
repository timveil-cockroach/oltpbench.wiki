# SmallBank

> This workload models a banking application where transactions perform simple read and update operations on customers’ accounts [11]. All of the transactions involve a small number of tuples. The transactions’ access patterns are skewed such that a small number of accounts receive most of the requests. We also extended the original SmallBank implementation to include an additional transaction that transfers money between accounts. 

* http://www.vldb.org/pvldb/vol7/p277-difallah.pdf
* https://ses.library.usyd.edu.au/bitstream/handle/2123/5353/michael-cahill-2009-thesis.pdf

## Tested Databases
* [PostgreSQL](https://www.postgresql.org/)
* [MySQL](https://www.mysql.com/products/community/)
* [CockroachDB](https://www.cockroachlabs.com/)

## Schema

[[https://raw.githubusercontent.com/wiki/timveil-cockroach/oltpbench/img/smallbank.png|alt=SmallBank]]
