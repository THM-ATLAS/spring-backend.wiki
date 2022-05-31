# Rollen 
## Rollentypen 
### Globale Rollen
Rollen die einem User auf der Ganzen Seite zugeordnet sind

Einem User können mehrere Rollen zugewiesen werden

### Lokale Rollen
Rollen, die einem User und einem Modul zugeodnet sind

In einem Modul kann ein User nur eine Rolle haben

User können einem Modul momentan nur von Teachern des Moduls hinzugefügt werden

User sollen sich später noch selbst enschreiben können, wie in Moodle je nach Moduleintstellung auch mit passwort

## Guest ID = 1
### Global 
Für Nutzer, die sich nicht mit der THM-Nutzerkennung anmelden können / wollen.

Manuell registrierten Usern wird die Rolle Guest zugewiesen

Können in Modulen nur Public / Öffentliche Aufgaben sehen

## Student ID = 2
### Global
Für Studierende der THM. 

Anmeldung erfolgt über LDAP mit Nutzerkennung und gleichem Passwort wie die THM-Mail

Rolle Student wird Studenten beim ersten Anmelden zugeswiesen 

Können sich in Modulen einschreiben, um private Aufgaben sehen zu können

### Modul
Unabhängig von Globaler Rolle wird jedem, der in ein Modul zugewiesen wird die Rolle Student zugewiesen

Kann Abgaben zu Aufgaben erstellen


## Tutor ID = 3
### Lokal (ONLY)
Rolle kann von Teacher des Moduls Studenten zugewiesen werden

Rolle kann von Teacher des Moduls entfernt werden

Rechte im Modul hängen von den Moduleinstellungen ab

## Teacher ID = 4
### Global
Für Dozenten der THM.

Anmeldung erfolgt über LDAP mit Nutzerkennung und gleichem Passwort wie die THM-Mail

Rolle wird beim ersten Anmelden zugeswiesen

Kann Module erstellen


### Modul
Rolle kann von Teacher des Moduls den lokalen Studenten oder Tutoren zugewiesen werden
Rolle kann von Admin entfernt werden 
Kann Moduleinstellungen bearbeiten 
Kann Aufgaben in Modulen erstellen

## Admin ID = 5
### Global (ONLY)
Rolle kann über Datenbank oder von anderem Admin zu Usern hinzugefügt werden

Kann anderen Usern Globale Rollen Hinzufürgen 

Kann allen Modulen beitreten und Moduleinstellungen bearbeiten


