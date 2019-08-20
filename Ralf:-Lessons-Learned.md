# Ralf: Lessons Learned

Eine unorganisierte Liste von Dingen, die ich bei der Arbeit an diesem Projekt gelernt habe:

### permissionerror: [errno 13] permission denied / flask

Die Implementierung des APIs mit Flask lief ohne Probleme unter Windows auf Port 81. Beim Versuch den selben Code unter Linux (wsl) laufen zu lassen, wurde der o.g. Fehlercode ausgegeben.

Offensichtlich gibt es unter Linux sog. privileged ports (1 - 1023). 

Wenn man einen Testserver laufen lassen will, sollte man ihn mit einer höheren Portnummer betreiben.

Siehe auch [Stack Overflow](https://stackoverflow.com/questions/38298652/permissionerror-errno-13-permission-denied-flask-run)

### Use SQLAlchemy in wsl with PostgreSQL in a container

* Run the PostgreSQL server: ```docker run --rm -it -p 5432:5432 postgres``` *This server is accessible to the user ```postgres``` without a password*.

* Run the PostgreSQL client from a command line inside the container: ```docker exec -it -u postgress <container-id> bash``` This is not strictly necessary but allows you to take a look at the database without using SQLAlchemy.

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



## Abandoning SQLAlchemie (for now)

After tinkering with sqla for a while I decided against using it to implement the api. For two tables and maybe two views and especially an api that does not use elaborate object graphs but just deals with single rows for data manipulation, it is just not necessary. 

We are using psycopg2 directly. Maybe we will return to an ORM later in the project.

## Using Containers Everywhere
### The Problem
In the commit [Abandon SQLAlchemy](https://github.com/ralfkret/hvz/commit/e47977f3b9afa1ba16ea5f66cec1aaa854b039e3) containers are used for functional testing of the api. So the api and the database are running in their own container.
There are several problems with this:
1. Testing gets slow: The containers start fast enough. But the tests have to wait for the services inside the containers to be ready (PosgreSQL and the flask app). This is done right now with the package ```retry```. Whats more, the api container needs to be rebuild if there are changes to the api (which will happen because we are testing the api). This rebuild is quite slow at the moment. 

2. We add a dependency to the ```docker```-package to manage the containers. As we do not have a good story do distinguish between dev and prod dependencies this package with all its dependencies gets installed in the api-container as well.

### The Solution
**Don't run everything in its own container!**

* Run a container with PostgreSQL in your development environment. Publish its default port on localhost. It is your responsibility to start/manage that container. Or: If you don't mind polluting your environment just install PostgreSQL in your dev environment.
* The api is run as a subprocess of the tests. The api must be configurable via the command line or via environment vars.
* The api tests are responsible to set up the database.