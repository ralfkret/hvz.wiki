# Ralf: Lessons Learned

Eine unorganisierte Liste von Dingen, die ich bei der Arbeit an diesem Projekt gelernt habe:

### permissionerror: [errno 13] permission denied / flask

Die Implementierung des APIs mit Flask lief ohne Probleme unter Windows auf Port 81. Beim Versuch den selben Code unter Linux (wsl) laufen zu lassen, wurde der o.g. Fehlercode ausgegeben.

Offensichtlich gibt es unter Linux sog. privileged ports (1 - 1023). 

Wenn man einen Testserver laufen lassen will, sollte man ihn mit einer höheren Portnummer betreiben.

Siehe auch [Stack Overflow](https://stackoverflow.com/questions/38298652/permissionerror-errno-13-permission-denied-flask-run)

### Use SQLAlchemy in wsl with PostgreSQL in a container

* Run the PostgreSQL server: ```docker run --rm -it postgres``` *This server is accessible to the user ```postgres``` without a password*
* Get the IP of the server: Use ```docker inspect <container-id> | grep IPAddress```. 
* Run the PostgreSQL client from a container: ```docker run -it --rm jbergknoff/postgresql-client postgresql://postgres@10.255.0.2:5432/```. Replace the IP address with the one you found out in the previous step. This is not strictly necessary but allows you to take a look at the database without using SQLAlchemy.
* SQLAlchemy uses the package ```psycopg2```. If you try to install it with pip, it wants to be build from source. So just use ```pip install psycopg2-binary```

### SQLAlchemy: What does "Flush" mean?
In the [SQLAlchemy docs](https://docs.sqlalchemy.org/en/13/orm/tutorial.html#adding-and-updating-objects) you may read the following statement:
```
To persist our User object, we add() it to our Session:

>>> ed_user = User(name='ed', fullname='Ed Jones', nickname='edsnickname')
>>> session.add(ed_user)
At this point, we say that the instance is pending; no SQL has yet been issued and the object is not yet represented
 by a row in the database. The Session will issue the SQL to persist Ed Jones as soon as is needed, using a process
 known as a flush. If we query the database for Ed Jones, all pending information will first be flushed, and the
 query is issued immediately thereafter.
```

But it is important to note, that this *flush* is **not** a commit. The changes are not visible via other connections to the database.