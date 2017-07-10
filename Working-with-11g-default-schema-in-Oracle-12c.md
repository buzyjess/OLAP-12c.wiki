Install OLAP  11g schema example in 12c. 

This page has got the Oracle schema which has been modified to suite the oracle 12C PDB DB creation. 
With Oracle 12c, Oracle introduced the concept of Multi-tenant DB's . It introduced the concept of Container DB's and Pluggable DB's.
Container DB is the parent DB as I would call it and to it the users add/pluggable DBs. 
The pluggable DB's are low resource intensive DB's . 
More about Pluggable DB's and their installation is in the below. 

The important concept or differences that I identified working with are 

1) Container DB 
2) Pluggable DB
3) Concept of Session inside a Container 
4) Global users and pluggable users . 

[Overview of the Multitenant Architecture](https://docs.oracle.com/database/121/CNCPT/cdblogic.htm#CNCPT89261)

[Concepts for Database Administrators](https://docs.oracle.com/database/121/CNCPT/cncptdba.htm#CNCPT827)
