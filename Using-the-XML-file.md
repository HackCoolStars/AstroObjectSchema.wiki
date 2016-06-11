The [schema.xml](https://github.com/ivh/StellarDatabase/blob/master/schema.xml) file in the repository is intended to be used with the [wwwsqldesigner](https://github.com/ondras/wwwsqldesigner) software downloadable from GitHub or run directly [with their live demo](http://ondras.zarovi.cz/sql/demo/?keyword=default). Just press the `Save/Load` button to load the XML file into the program to view the schema (and possibly edit it). 

## Exporting to MySQL

To use the schema with [MySQL](https://www.mysql.com/), easiest is to use the [schema.sql](https://github.com/ivh/StellarDatabase/blob/master/schema.xml) file distributed in this repo. If you made modifications to the schema using wwwsqldesigner you can use the `Generate SQL (mysql)` button to create your own `schema.sql` file. 

You can then use this to automatically create the MySQL database schema with 

    mysql -u root -p [DB_NAME] < path/to/schema.sql

## Exporting to SQLite3

Unfortunately, the wwwsqldesigner only exports to MySQL format. To export to [SQLite3](https://www.sqlite.org) you need to take a few extra steps. Easiest is to supply the [schema.sqlite](https://github.com/ivh/StellarDatabase/blob/master/schema.sqlite) file from the repository. If you made changes however, you need to convert the `.sql` file to be loadable in sqlite. You can use [mysql2sqlite](https://github.com/dumblob/mysql2sqlite] to convert the `sql` dump file from wwwsqldesigner into a file `dump_sqlite` loadable by sqlite:

    ./mysql2sqlite.sh ../StellarDatabase/schema.xml > dump.sqlite

You should then be able to build the schema with 

    sqlite3 test.sqlite < dump.sqlite

> Unfortunately you may face errors in this conversion. If you do, you should make sure that each `CREATE` statement is properly ended with a `);`. You may also need to remove spurious `);` that appears at the end of the `dump.sqlite` file.

