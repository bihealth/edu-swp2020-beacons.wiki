## SQLite
### Allgemein
* direkte Einbindung in Anwendung ohne weitere Server Software - nicht server basiert!
* DB besteht aus einer Datei
* keine Server-Client Architektur
* Prozesse/Anfragen nur nacheinander, zeitliche Dauer festsetzbar
* Zugriffsberechtigung über Dateisystem gesteuert

### SQLstatement
```SQL
SELECT *
FROM variants
WHERE chr = '1', pos = '1', alt = 'C', ref = 'A'
```
### Einbindung in Python
### sqlite3/ apsw
* SQL interface compliant mit DB-API 2.0 = PEP 249
* apsw nutzt diesen compliant nicht
* apsw erlaubt die Nutzung verschiedener threads
* connection und communicate mit DB:
```python
#build connection and creates database
con = splite3.connect('test.db')
con = apsw.connect('test.db')

#open cursor to "communicate/work" with DB
c = con.cursor()
c.execute('''CREATE TABLE variants
             (ID, chr, pos, alt, ref, number)''')
c.execute("INSERT INTO variants VALUES
             (1, '4', 2043, 'A', 'C', 3)")

#close and commit connection
con.commit()
con.close()
```

## Links / Tutorials / Quellen
[1] <https://sqlite.org/different.html>

[2] <https://www.w3schools.com/sql/>

[3] <https://docs.python.org/3.4/library/sqlite3.html>

[4] <https://www.sqlitetutorial.net/sqlite-python/>

[5]<https://wiki.ubuntuusers.de/SQLite/>

[6]<https://rogerbinns.github.io/apsw/>