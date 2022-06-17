# Path
[[src/main/kotlin/com/example/atlasbackend/classes|https://github.com/THM-ATLAS/spring-backend/tree/master/src/main/kotlin/com/example/atlasbackend/classes]]

# Klassen

## AtlasModule
AtlasModule ist das Module, wie es in der Datanbank als Tabelle [[module|Datenbank#module]] zu finden ist und mit `@Table("module")` gekennzeichnet.
Es enthält die Variablen:
* `module_id :Int` Einzigartige ID. Es handelt sich um den Primärschlüssel und ist mit `@Id` gekennzeichnet.
* `name :String` der Name des Moduls.
* `description: String` eine kurze Beschreibung des Moduls.

## AtlasUser
AtlasUser ist der Nutzer, wie er in der Datenbank als Tabelle [[user|Datenbank#user]] zu finden ist. 
Es enthält die Variablen:
* `user_id :Int` Einzigartige ID. Es handelt sich um den Primärschlüssel und ist mit `@Id` gekennzeichnet.
* `name :String` der Name des Nutzers.
* `username :String` der login-Benutzername.
* `email :String` die E-Mail des Nutzers.
* `(private) password :String` Wert für Passwort des Nutzers.

zusätzlich zu Datenbank-Variablen:
* `roles :MutableCollection<Role> = mutableListOf` Liste der Rollen die zum Nutzer gehören.

Der AtlasUser ist auch Teil des UserDetails Interface. Dies ist Teil der [[Security|Security#atlasuser]] 

## Exercise 
Exercise ist die Aufgabe, wie sie in der Datenbank als Tabelle [[exercise|Datenbank#exercise]] zu finden ist.
Sie enthält die Variablen:
* `exercise_id` Einzigartige ID. Es handelt sich um den Primärschlüssel und ist mit `@Id` gekennzeichnet.
## ExerciseRet
## ExerciseType
## ModuleUser
## Rating
## Role
## Submission
## Tag
## UserSettings