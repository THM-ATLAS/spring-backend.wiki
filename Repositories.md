# Überblick
Die Repositories ermöglichen eine Kommunikation mit der Datenbank.

Das Repository muss mit der Annotation `@Repository` gekennzeichnet werden.

## Pfad
[[src/main/kotlin/com/example/atlasbackend/repository|https://github.com/THM-ATLAS/spring-backend/tree/development/src/main/kotlin/com/example/atlasbackend/repository]]

# unsere Repositories
Unsere Repositories erben von CrudRepository, wodurch sie schon einige einfache Funktionen anbieten. 

Um weitere Funktionen zu ermöglichen, kann man Funktionen mit der Annotation `@Query("...")` eine Query angeben, welche dann auf der Datenbank ausgeführt wird und Daten zurückgibt. Falls die Query Daten verändert, wie zB. INSERT, UPDATE, DELETE muss zusätzlich die Annotation `@Modifying` angegeben werden.

Um Parameter an die Query weiterzugeben, muss man in den Funktionsargumenten die Annotation `@Param("name")` mit Parameternamen angeben und kann diese dann in der Query mit `:name` benutzen

## ExerciseRepository
### Pfad
[[src/main/kotlin/com/example/atlasbackend/repository/ExerciseRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/ExerciseRepository.kt]]

### Funktionen
* `getExercisesByModule` gibt mit Eingabe (der Id eines Moduls) alle Aufgaben des Moduls zurück.
* `getExercisesByUser` gibt mit Eingabe (der Id eines Users) alle Aufgaben auf die ein User Zugriff hat zurück.
* `getModuleByExercise` gibt mit Eingabe (der Id einer Aufgabe) das Modul zurück zu welchem eine Aufgabe gehört.


## ExerciseTypeRepository
### Pfad
[[src/main/kotlin/com/example/atlasbackend/repository/ExerciseTypeRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/ExerciseTypeRepository.kt]]

### Funktionen
* `getExerciseTypeName` gibt mit Eingabe (der Id des Typs) den Namen eines Typs zurück.
* `getExerciseTypeID` gibt mit der Eingabe (des Namens eines Typs) die ID eines Typs zurück.

## ModuleRepository
### Pfad
[[src/main/kotlin/com/example/atlasbackend/repository/ModuleRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/ModuleRepository.kt]]

### Funktionen
* `addUser` fügt mit der Eingabe (der Id des User, Moduls und Rolle) einen User mit einer Rolle einem Modul hinzu. 
* `getUsersByModule` gibt mit der Eingabe (der Id des Moduls) alle User des Moduls zurück.
* `getModuleRoleByUser` gibt mit der Eingabe (der Id des User und Moduls) die Rolle die der user im Modul hat zurück.
* `updateUserModuleRole` bearbeitet mit der Eingabe (der Id der Rolle, Users, Moduls) die Rolle eines Users in einem Modul.
* `removeUser` entfernt mit der Eingabe (der Id des Users und Moduls) einen user aus einem Modul.

## RatingRepository
### Pfad
[[src/main/kotlin/com/example/atlasbackend/repository/RatingRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/RatingRepository.kt]]

### Funktionen
* `getByExerciseId` gibt mit der Eingabe (der Id der Aufgabe) alle Bewertungen der Aufgabe zurück.
* `getByUserId` gibt mit der Eingabe (der Id des Users) alle Bewertung des Users zurück.
* `averageExerciseRating` gibt mit der Eingabe (der Id der Aufgabe) die durchschnittliche Bewertung der Aufgabe zurück.

## RoleRepository
### Pfad
[[src/main/kotlin/com/example/atlasbackend/repository/RoleRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/RoleRepository.kt]]

### Funktionen
* `getRolesByUser` gibt mit der Eingabe (der Id des Users) alle Rollen die der user hat zurück.
* `giveRole` fügt mit der Eingabe (der Id des Users und der Rolle) dem User eine Rolle hinzu.
* `removeRole` entfernt mit der Eingabe (der Id des Users und der Rolle) die Rolle eines Users.

## SettingsRepository
### Pfad
[[src/main/kotlin/com/example/atlasbackend/repository/SettingsRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/SettingsRepository.kt]]

### Funktionen
* `createSettings` erstellt mit der Eingabe (der Id des User ) die Einstellungen eines Users.

## SubmissionRepository
### Pfad
[[src/main/kotlin/com/example/atlasbackend/repository/SubmissionRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/SubmissionRepository.kt]]

### Funktionen
* `getSubmissionsByExercise` gibt mit der Eingabe (der Id der Aufgabe) alle Abgaben einer Aufgabe zurück.
* `getSubmissionsByUser` gibt mit der Eingabe (der Id eines Users) alle Abgaben eines Users zurück.
 
## TagRepository
### Pfad
[[src/main/kotlin/com/example/atlasbackend/repository/TagRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/TagRepository.kt]]

### Fuktionen
* `getExerciseTags` gibt mit der Eingabe (der Id der Aufgabe) alle Tags einer Aufgabe zurück.
* `addExerciseTag` fügt mit der Eingabe (der Id der Aufgabe und des Tags) ein Tag einer Aufgabe hinzu.
* `removeExerciseTag` entfernt mit der Eingabe (der Id der Aufgabe und des Tags) einen Tag von einer Aufgabe.

## UserRepository
### Pfad
[[src/main/kotlin/com/example/atlasbackend/repository/UserRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/UserRepository.kt]]

### Funktionen
* `testForUser` gibt mit der Eingabe (eines usernames) die Liste aller User mit diesem Namen zurück.
* `getPassword` gibt mit der Eingabe (eines usernames) den Wert des Passwort des Users zurück.
* `addPassword` bearbeitet mit der Eingabe (eines usernames und passwort) das Passwort eines Users.

