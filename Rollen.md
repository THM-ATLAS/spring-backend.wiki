# Rollen 
## Rollentypen 
### Globale Rolle
Rollen die einem User auf der Ganzen Seite zugeordnet sind

Einem User können mehrere Rollen zugewiesen werden

### Lokale Rolle
Rollen, die einem User und einem Modul zugeodnet sind

In einem Modul kann ein User nur eine Rolle haben

User können einem Modul momentan nur von Teachern des Moduls hinzugefügt werden

User sollen sich später noch selbst enschreiben können, wie in Moodle je nach Moduleintstellung auch mit passwort

## Guest ID = 1
### Global 
Für Nutzer, die sich nicht mit der THM-Nutzerkennung anmelden können / wollen.

Manuel registrierenden Usern wird die Rolle Guest zugewiesen

### Lokal 
Können in Modulen nur Public / Öffentliche Aufgaben sehen

## Student ID = 2
### Global
Für Studierende der THM. 

Anmeldung erfolgt über LDAP mit Nutzerkennung und gleichem Passwort wie die THM-Mail

Rolle Guest wird Studenten beim ersten Anmelden zugeswiesen 

können sich in Modulen einschreiben um private Aufgaben sehen zu können

### Lokal
Unabhängig von Globaler Rolle wird jedem der sich in ein Modul einschreibt die Rolle Student zugewiesen


## Tutor ID = 3
### Lokal (ONLY)
Rolle kann von Teacher des Moduls Studenten zugewiesen werden

Rolle kann von Teacher des Moduls entfernt werden

## Teacher ID = 4
### Global
Für Dozenten der THM.

Anmeldung erfolgt über LDAP mit Nutzerkennung und gleichem Passwort wie die THM-Mail

Rolle wird beim ersten Anmelden zugeswiesen

### Lokal
Rolle kann von Teacher des Moduls Studenten zugewiesen werden
Rolle kann von Admin entfernt werden 

## Admin ID = 5
### Global (ONLY)
Kann über Datenbank oder von anderem Admin zu User Hinzugefügt werden

Kann anderen Usern Globale Rollen Hinzufürgen 

Hat in jedem Modul die gleichen Rechte wie Lokale Rolle Teacher


