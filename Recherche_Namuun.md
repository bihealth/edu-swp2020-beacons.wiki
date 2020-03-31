# Was ist SQL? 

=> Datenbanksprache
* zur Definition von Datenstrukturen
* zum Bearbeiten (Einfügen, Verändern, Löschen) und Abfragen von darauf basierenden Datenbeständen
* relationale Algebra (Menge von Operationen zur Manipulation von Relationen)

[Quelle 1](https://de.wikipedia.org/wiki/SQL)

# Was ist SQLite? 

=> Programmbibliothek, die ein relationales Datenbanksystem enthält
* Durch das Einbinden der Bibliothek wird die Anwendung um Datenbankfunktionen erweitert, ohne auf externe Softwarepakete angewiesen zu sein.
* SQLite-Datenbank besteht aus einer einzigen Datei, die alle Tabellen, Indizes, Views, Trigger usw. enthält.  
* Python enthält SQLite in der Standardausstattung 
* uses dynamic types for tables. It means you can store any value in any column, regardless of the data type.
* allows a single database connection to access multiple database files simultaneously. This brings many nice features like joining tables in different databases or copying data between databases in a single command.

[Quelle 2.1](https://www.sqlitetutorial.net/what-is-sqlite/)
[Quelle 2.2](https://de.wikipedia.org/wiki/SQLite)

## How to use?
SQLite is developed using ANSI-C. The source code is available as a big sqlite3.c and its header file sqlite3.h. If you want to develop an application that uses SQLite, you just need to drop these files into your project and compile it with your code.

[SQLite Commands](https://www.sqlitetutorial.net/sqlite-commands/) _e.g. how to save the result of a query into a file_

**features**: self-contained, serverless, zero-configuration, transactional.

self-contained: 
* it requires minimal support from the operating system or external library
 
serverless: 
* integrated with the application that accesses the database
* applications interact with the SQLite database read and write directly from the database files stored on disk.

transactional: 
* means all queries and changes are Atomic, Consistent, Isolated, and Durable.

[Quelle 3](https://www.sqlitetutorial.net/what-is-sqlite/)

## SQLite Python:
_Zwei Möglichkeiten:_  
1. PySQLite: nur für Anwendungen, die ausser SQLite andere Datenbanken benutzen sollen.
2. APSW: für Anwendungen, die nur SQLite Datenbank nutzen sollen. => *für unser Projekt* 

### How to work with SQLite database library using Python:  

1. **Creating an SQLite database** from a Python program: using the sqlite3 module.
  * create a Connection object through a function create_connection() that represents the database using the connect() function of the sqlite3 module
  * connect() is inside create_connection() and opens a connection to an SQLite database. It returns a Connection object that represents the database. 
  * the database file can be in the memory (RAM) or on disk. 

2. **Create tables** in SQLite database using Python: using the sqlite3 module.
 * First, create a Connection object using the connect() function of the sqlite3 module.
 * Second, create a Cursor object by calling the cursor() method of the Connection object.
 * Third, pass the CREATE TABLE statement to the execute() method of the Cursor object and execute this method.

3. **Inserting data** into the SQLite database in Python: using the sqlite3 module.
 * First, connect to the SQLite database by creating a Connection object.
 * Second, create a Cursor object by calling the cursor method of the Connection object.
 * Third, execute an INSERT statement. If you want to pass arguments to the INSERT statement, you use the question mark (?) as the placeholder for each argument.

4. **Updating data** in the SQLite database using Python: using Python.
 * First, create a database connection to the SQLite database using the connect() function. 
 * Once the database connection created, you can access the database using the Connection object.
 * Second, create a Cursor object by calling the cursor() method of the Connection object.
 * Third, execute the UPDATE statement by calling the execute() method of the Cursor object.

5. **Selecting data**: this tutorial shows you how to query data in an SQLite database from a Python program.
 * First, establish a connection to the SQLite database by creating a Connection object.
 * Next, create a Cursor object using the cursor method of the Connection object.
 * Then, execute a  SELECT statement.
 * After that, call the fetchall() method of the cursor object to fetch the data.
 * Finally, loop the cursor and process each row individually.

6. **Deleting data** from a Python program: guides you how to delete one or more rows in a table from a table using Python sqlite3 module API.
 * First, establish a connection the SQLite database by creating a Connection object using the connect() function.
 * Second, to execute a DELETE statement, you need to create a Cursor object using the cursor() method of the Connection object.
 * Third, execute the  DELETE statement using the execute() method of the Cursor object. In case you want to pass the arguments to the statement, you use a question mark ( ?) for each argument.

7. **Find duplicates**:
 * use the SQLite SELECT DISTINCT clause to remove duplicate rows in the result set
   [[1]](https://www.sqlitetutorial.net/sqlite-select-distinct)
 * find duplicate column value 
  [[2]](https://stackoverflow.com/questions/21980064/find-duplicate-column-value-in-sqlite)
  [[3]](https://grox.net/sysadm/db/sqlite_find_dupes)

[SQLite Python](https://www.sqlitetutorial.net/sqlite-python/)
