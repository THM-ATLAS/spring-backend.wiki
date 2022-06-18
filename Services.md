# Überblick
Die Services kümmern sich um die Logik des Backend. Sie überprüfen und steuern die Eingaben und Ausgaben.

Die Hauptaufgaben sind:
* Überprüfen der Berechtigung des Anfragenden, ob der User eine Rolle mit genügenden Rechten hat.
* Überprüfen der Eingabedaten, ob mit diesen weitergearbeitet werden kann oder ob diese Fehler verursachen würden.
* Interaktion mit den Repositories, welche die gefragten Daten aus der Datenbank anfordern.
* Rückgabe der Daten in gewünschter Form, das Umwandeln von Datenbankinhalten zu Inhalten die das Frontend anzeigen möchte.
 
## Path
[[src/main/kotlin/com/example/atlasbackend/service|https://github.com/THM-ATLAS/spring-backend/tree/development/src/main/kotlin/com/example/atlasbackend/service]]

# unsere Services
## ExerciseService
## ModuleService
## RatingService
## RoleService
## SettingsService
## SubmissionService
## TagService
## UserService