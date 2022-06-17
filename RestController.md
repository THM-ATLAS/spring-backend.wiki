
# Erstellen 
Ein RestController ist eine Klasse welche mit der Annotation `@RestController` angegeben wird.
RestControllern wird ein [[Service|Services]] übergeben welcher sich um die Verarbeitung der Daten befasst.


# Path
[[src/main/kotlin/com/example/atlasbackend/controller|https://github.com/THM-ATLAS/spring-backend/tree/master/src/main/kotlin/com/example/atlasbackend/controller]]

# Mapping 
In unseren RestControllern Mappen wir unsere Restful API.
Allen RestControllern wir die Annotation `@RequestMapping("/api/")` zugewiesen.

Für jede unsere Hauptrouten erstellen wir einen Controller, welcher sich mit dieser Route befasst.

Innerhalb der RestController wird Funktionen über Annotations eine Route zugewiesen : 
* `@GetMapping(/route/...)`
* `@PostMapping(/route/...)`
* `@PutMapping(/route/...)`
* `@DeleteMapping(/route/...)`

# Funktionen 
In den Funktionen werden die Daten der Request an die [[Services|Services]] weitergegeben.

In den Argumenten der Funktion kann man mit der Annotation `@RequestBody` den body der Request übergeben und mit `@PathVariable` die Pfadvariable übergeben.

## Security 
Um überprüfen zu können welche Rechte der Nutzer hat der gerade eine Request gesendet hat muss in jeder Funktion der principal / user übergeben werden, dies erfolgt über die Annotation `@AuthenticationPrincipal`. 

# API Documentation 
In den RestControllern wird außerdem die Swagger [[API Documentation|API Documentation]] für die einzelnen Routen angepasst.

# Unsere RestController
## ExerciseController
Der ExerciseController befasst sich mit den [[Aufgaben|Klassen#Exercise]] und [[Aufgabentypen|Klassen#ExerciseType]] .
### Path
[[src/main/kotlin/com/example/atlasbackend/controller/ExerciseController.kt|https://github.com/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/controller/ExerciseController.kt]]

### Augaben
Es können Aufgaben angefragt, erstellt, bearbeitet und gelöscht werden:
* `GET /exercises` gibt alle Aufgaben aus
* `GET /exercises/{exerciseID}` gibt die Aufgabe mit ID aus
* `GET /exercises/user/{userID}` gibt alle Aufgaben auf die ein User Zugriff hat aus
* `GET /exercises/module/{modID}` gibt alle Aufgaben aus die einem Modul angehören
* `POST /exercises` erstellt die Aufgabe aus dem Requestbody 
* `PUT /exercises` bearbeitet die Aufgabe im Requestbody
* `DELETE /exercises/{exerciseID}` löscht aufgaben mit ID

### Aufgaben-Typen

Es können Aufgabentypen angefragt werden:
* `GET /exercises/types` gibt alle Typen von Ausgaben aus 

## ModuleController
Der ModuleController befasst sich mit [[Modulen|Klassen#AtlasModule]] und [[Modulmitgliedschaften|Klassen#ModuleUser]].
### Path
[[src/main/kotlin/com/example/atlasbackend/controller/ModuleController.kt|https://github.com/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/controller/ModuleController.kt]]
### Module
Es können Module aufgerufen, erstellt, bearbeitet und gelöscht werden:
* `GET /modules` gibt alle Module aus
* `GET /modules/{moduleID}` gibt Modul mit angefragter ID aus
* `POST /modules` erstellt das Modul aus dem Requestbody
* `PUT /modules` bearbeitet das Modul aus dem Requestbody 
* `DELETE /modules/{moduleID}` löscht Modul mit ID

### Modulmitgliedschaften 
Es können ModuleMitgliedschaften aufgerufen, erstellt, bearbeitet und gelöscht werden:
* `GET /modules/users/{moduleID}` gibt alle User zurück die Mitglied in einem Modul sind
* `POST /modules/users/{moduleID}` fügt ModuleUser aus RequestBody zu Modul mit ID hinzu
* `POST modules/users/multiple/{moduleID}` fügt mehrere ModuleUser aus RequestBody zu Modul mit ID hinzu
* `PUT /modules/users/{moduleID}` bearbeitet ModuleUser im Modul mit ID
* `DELETE /modules/users/{moduleID}/{userID}` entfernt ModuleUser aus Modul
* `DELETE /modules/users/{moduleID}` entfernt alle ModuleUser aus RequestBody aus Modul mit ID
## RatingController
Der RatingController befasst sich mit [[Ratings|Klassen#Rating]]
### Path
[[src/main/kotlin/com/example/atlasbackend/controller/RatingController.kt|https://github.com/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/controller/RatingController.kt]]
## RoleController
Der RoleController befasst sich mit [[Rollen|Klassen#Role]]
### Path
[[src/main/kotlin/com/example/atlasbackend/controller/RoleController.kt|https://github.com/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/controller/RoleController.kt]]
## SettingsController
Der SettingsController befasst sich mit [[Einstellungen|Klassen#UserSettings]]
### Path
[[src/main/kotlin/com/example/atlasbackend/controller/SettingsController.kt|https://github.com/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/controller/SettingsController.kt]]
## SubmissionController
Der SubmissionController befasst sich mit [[Abgaben|Klassen#Submission]]
### Path
[[src/main/kotlin/com/example/atlasbackend/controller/SubmissionController.kt|https://github.com/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/controller/SubmissionController.kt]]
## TagController
Der TagController befasst sich mit [[Aufgabentags|Klassen#Tag]]
### Path
[[src/main/kotlin/com/example/atlasbackend/controller/TagController.kt|https://github.com/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/controller/TagController.kt]]
## UserController
Der UserController befasst sich mit [[Nutzern|Klassen#AtlasUser]]
### Path
[[src/main/kotlin/com/example/atlasbackend/controller/UserController.kt|https://github.com/THM-ATLAS/spring-backend/blob/master/src/main/kotlin/com/example/atlasbackend/controller/UserController.kt]]








