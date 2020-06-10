# Telecom Application Transaction Processing (TATP)

> The TATP benchmark simulates a typical Home Location Register (HLR) database used by a mobile carrier. The HLR is an application mobile network operators use to store all relevant information about valid subscribers, including the mobile phone number, the services to which they have subscribed, access privileges, and the current location of the subscriber's handset. Every call to and from a mobile phone involves look ups against the HLRs of both parties, making it a perfect example of a demanding, high-throughput environment where the workloads are pertinent to all applications requiring extreme speed: telecommunications, financial services, gaming, event processing and alerting, reservation systems, and so on. 

* http://www.vldb.org/pvldb/vol7/p277-difallah.pdf
* http://tatpbenchmark.sourceforge.net/

## Tested Databases
* [PostgreSQL](https://www.postgresql.org/)
* [MySQL](https://www.mysql.com/products/community/)
* [CockroachDB](https://www.cockroachlabs.com/)

## Schema

[[https://raw.githubusercontent.com/wiki/timveil-cockroach/oltpbench/img/tatp.png|alt=TATP]]
