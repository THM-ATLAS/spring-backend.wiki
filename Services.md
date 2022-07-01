# Überblick
## Path
[[src/main/kotlin/com/example/atlasbackend/service|https://github.com/THM-ATLAS/spring-backend/tree/development/src/main/kotlin/com/example/atlasbackend/service]]

## Erstellung
Services sind Klassen welche mit der Annotation `@Service` gekennzeichnet sind.
Im Konstruktor werden ihnen alle [[Repositories|Repositories]] übergeben, die der Service braucht um seine Aufgaben zu erfüllen. 

## Aufgaben
Die Services werden von den [[RestControllern|RestController]] aufgerufen und kümmern sich um die Logik des Backend. Sie überprüfen und steuern die Eingaben und Ausgaben.

Die Hauptaufgaben sind:
* Überprüfen der Berechtigung des Anfragenden, ob der User eine Rolle mit genügenden Rechten hat.
* Überprüfen der Eingabedaten, ob mit diesen weitergearbeitet werden kann oder ob diese Fehler verursachen würden.
* Interaktion mit den Repositories, welche die gefragten Daten aus der Datenbank anfordern.
* Rückgabe der Daten in gewünschter Form, das Umwandeln von Datenbankinhalten zu Inhalten die das Frontend anzeigen möchte.
 


# unsere Services
## ExerciseService
## ModuleService
## RatingService
## RoleService
## SettingsService
## SubmissionService
## TagService
## UserService