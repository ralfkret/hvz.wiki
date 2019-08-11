# Ralf: Lessons Learned

Eine unorganisierte Liste von Dingen, die ich bei der Arbeit an diesem Projekt gelernt habe:

### permissionerror: [errno 13] permission denied / flask

Die Implementierung des APIs mit Flask lief ohne Probleme unter Windows auf Port 81. Beim Versuch den selben Code unter Linux (wsl) laufen zu lassen, wurde der o.g. Fehlercode ausgegeben.

Offensichtlich gibt es unter Linux sog. privileged ports (1 - 1023). 

Wenn man einen Testserver laufen lassen will, sollte man ihn mit einer höheren Portnummer betreiben.

Siehe auch [Stack Overflow](https://stackoverflow.com/questions/38298652/permissionerror-errno-13-permission-denied-flask-run)