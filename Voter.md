# Voter

> The Voter workload is derived from the software system used to record votes for a Japanese and Canadian television talent show. As users call in to vote on their favorite contestant during the show, the application invokes transactions that update the total number of votes for each contestant. The DBMS records the number of votes made by each user up to a fixed limit. A separate transaction is periodically invoked to compute vote totals during the show. This benchmark is designed to saturate the DBMS with many short-lived transactions that all update a small number of records. 

* http://www.vldb.org/pvldb/vol7/p277-difallah.pdf
* https://github.com/VoltDB/voltdb/tree/master/examples/voter

## Tested Databases
* [PostgreSQL](https://www.postgresql.org/)
* [MySQL](https://www.mysql.com/products/community/)
* [CockroachDB](https://www.cockroachlabs.com/)

## Schema

[[https://raw.githubusercontent.com/wiki/timveil-cockroach/oltpbench/img/voter.png|alt=Voter]]