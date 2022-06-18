# Path
[[src/main/kotlin/com/example/atlasbackend/classes|https://github.com/THM-ATLAS/spring-backend/tree/master/src/main/kotlin/com/example/atlasbackend/classes]]

# Unsere Klassen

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
* `exercise_id :Int` Einzigartige ID. Es handelt sich um den Primärschlüssel und ist mit `@Id` gekennzeichnet.
* `module_id :Int` ID des Moduls, zu welchem die Aufgabe zugehörig ist.
* `type_id :Int` ID des Typs, dem die Aufgabe zugordnet ist.
* `title :String` Titel der Aufgabe.
* `content :String` Inhalt der Aufgabe.
* `description :String` kurze Beschreibung der Aufgabe.
* `exercisePublic :Boolean` Angabe ob Aufgabe Öffentlich ist, mit Annotation @field:Column("public") der Datenbank zugeordnet.

## ExerciseRet
ExerciseRet ist die Aufgabe, die wir bei Anfragen zurückgeben/**Ret**urn. Sie enthält Inhalte aus mehreren Tabellen der Datenbank.

Sie enthält die Variablen:
* `exercise_id :Int` Einzigartige ID.
* `module :AtlasModule` Das Modul, zu welchem die Aufgabe zugehörig ist.
* `title :String` Titel der Aufgabe.
* `content :String` Inhalt der Aufgabe.
* `description :String` kurze Beschreibung der Aufgabe.
* `exercisePublic :Boolean` Angabe ob Aufgabe Öffentlich ist.
* `avgRating :Float?` die Durchschnittliche Bewertung der Aufgabe, bei keinen Bewertungen null.
* `type :String?` Typ, welcher der Aufgabe zugeordnet ist.
* `tags :List<Tags>` Liste der Tags die der Aufgabe zugeordnet sind.

## ExerciseType
ExerciseType ist der Type der einer Aufgabe zugeordnet werden kann, wie er in der Datenbank als Tabelle [[exercise_type|Datenbank#exercise_type]] zu finden ist. Dieser kann beschreiben, wie die Aufgabe selbst aussieht oder wie die Abgabe aussehen soll. 

Er enthält die Variablen:
* `type_id :Int` Einzigartige ID. Es handelt sich um den Primärschlüssel und ist mit `@Id` gekennzeichnet.
* `name :String` Name des Typs

## ModuleUser

## Rating
## Role
## Submission
## Tag
## UserSettings