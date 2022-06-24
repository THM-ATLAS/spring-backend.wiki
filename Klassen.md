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
AtlasUser ist der Nutzer, wie er in der Datenbank als Tabelle [[user|Datenbank#user]] zu finden ist und mit `@Table("user")` gekennzeichnet. 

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
Exercise ist die Aufgabe, wie sie in der Datenbank als Tabelle [[exercise|Datenbank#exercise]] zu finden ist und mit `@Table("exercise")` gekennzeichnet.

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
ExerciseType ist der Type der einer Aufgabe zugeordnet werden kann, wie er in der Datenbank als Tabelle [[exercise_type|Datenbank#exercise_type]] zu finden ist und mit `@Table("exercise_type")` gekennzeichnet. Dieser kann beschreiben, wie die Aufgabe selbst aussieht oder wie die Abgabe aussehen soll. 

Er enthält die Variablen:
* `type_id :Int` Einzigartige ID. Es handelt sich um den Primärschlüssel und ist mit `@Id` gekennzeichnet.
* `name :String` Name des Typs

## ModuleUser
ModuleUser ist ein User der Zurückgegeben wird, wenn nach einem User im Kontext zu einem Modul gefragt ist.

Er enthält die Variablen:
* `user_id :Int` ID des AtlasUsers.
* `module_role :Role` die Rolle die ein User in einem Modul annimmt.
* `name :String` der Name des Nutzers.
* `username :String` der login-Benutzername.
* `email :String` die E-Mail des Nutzers.

## Notification 
Notification ist die Benachrichtigung, wie sie in der Datenbank als Tabelle [[notification|Datenbank#notification]] zu finden ist und mit `@Table("notification")` gekennzeichnet.

Sie enthält die Variablen:
* `notification_id :Int` Einzigartige ID. Es handelt sich um den Primärschlüssel und ist mit `@Id` gekennzeichnet.
* `title :String` Titel der Benachrichtigung.
* `content :String` Textinhalt der Benachrichtigung.
* `time :Timestamp` Zeitpunkt der Erstellung der Benachrichtigung.
* `type_id :Int` die ID des Benachrichtigungstypen. 
* `module_id :Int?` die Id des zugehörigen Moduls, ist Nullable.
* `exercise_id :Int?` die Id der zugehörigen Aufgabe, ist Nullable.
* `submission_id :Int?` die Id der zugehörigen Abgabe, ist Nullable.

## NotificationRead
NotificationRead ist eine Notification die zusätzlich noch für den Anfragenden User die Informationen enthält ob dieser die Benachrichtigung schon gelesen hat.

Es enthält die Variabeln von `Notification` und die Variable read:
* `read :Boolean` Wahrheitswert um anzugeben ob die Benachrichtigung schon gelesen wurde.

## NotificationType
Notification ist der Typ einer Benachrichtigung, wie er in der Datenbank als [[notification_type|Datenbank#notification_type]] zu finden ist und mit `@Table("notification_type")` gekennzeichnet.

Er enthält die Variablen:
* `type_id :Int` Einzigartige ID. Es handelt sich um den Primärschlüssel und ist mit `@Id` gekennzeichnet.
* `name :String` Name/Bezeichnung des Typs.

## Rating
Rating ist die Bewertung einer Aufgabe, wie sie in der Datenbank als [[user_exercise_rating|Datenbank#user_exercise_rating]] zu finden ist und mit `@Table("user_exercise_rating")` gekennzeichnet.

Es enthält die Variablen:
* `rating_id :Int` Einzigartige ID. Es handelt sich um den Primärschlüssel und ist mit `@Id` gekennzeichnet.
* `user_id :Int` die ID des Users, der bewertet hat.
* `exercise_id :Int` die ID der Aufgabe, die bewertet wurde.
* `value :int` der Wert der Bewertung.

## Role
Role ist die Rolle die einem User zugewiesen werden kann, wie sie in der Datenbank als [[role|Datenbank#role]] zu finden ist und mit `@Table("role")` gekennzeichnet.

Sie enthält die Variablen:
* `role_id :Int` Einzigartige ID. Es handelt sich um den Primärschlüssel und ist mit `@Id` gekennzeichnet.
* `name :String` Name der Rolle.

## Submission
Submission ist die Abgabe eines Users zu einer Aufgabe, wie sie in der Datenbank als [[user_exercise_submission|Datenbank#user_exercise_submission]] zu finden ist und mit `@Table("user_exercise_submission")` gekennzeichnet.

Sie enthält die Variablen:
* `submission_id :Int` Einzigartige ID. Es handelt sich um den Primärschlüssel und ist mit `@Id` gekennzeichnet.
* `exercise_id` die ID der Aufgabe, zu der die Abgabe gehört.
* `user_id` die ID des User, der die Abgabe erstellt hat.
* `file :String` der Inhalt der Abgabe.
* `upload_time :Timestamp` der Zeitpunkt an, dem die Abgabe abgegeben wurde.
* `grade :Int?` die Note, mit der die Abgabe bewertet wurde.
* `teacher_id :Int?` die ID des Users/Teachers, der die Abgabe benotet hat.
* `comment :String` ein Kommentar zur Benotung der Abgabe 

## SubmissionRating
SubmissionRating ist die Bewertung einer Abgabe, sie besitzt ähnliche Variablen wie die Submission, aber nur die Variablen für die Bewertung, um dies leichter zu editieren.

Sie enthält die Variablen:
* `submission_id :Int` Einzigartige ID. Es handelt sich um den Primärschlüssel.
* `grade :Int?` die Note, mit der die Abgabe bewertet wurde.
* `teacher_id :Int?` die ID des Users/Teachers, der die Abgabe benotet hat.
* `comment :String` ein Kommentar zur Benotung der Abgabe 
 
## Tag
Tag ist der Aufgabentag, wie er in der Datenbank als [[tag|Datenbank#tag]] zu finden ist und mit `@Table("tag")` gekennzeichnet.

Er enthält die Variablen:
* `tag_id :Int` Einzigartige ID. Es handelt sich um den Primärschlüssel und ist mit `@Id` gekennzeichnet.
* `name :String` Name des Tags

## UserSettings
UserSettings sind die Einstellungen die Ein User vornehmen kann, wie sie in der Datenbank als [[user_settings|Datenbank#user_settings]] zu finden ist und mit `@Table("user_settings")` gekennzeichnet.

Sie enthalten die Variablen:
* `user_id :Int` Einzigartige ID. Es handelt sich um den Primärschlüssel und ist mit `@Id` gekennzeichnet. Die ID des Users zu dem die Einstellungen gehören.
* `language :String` die asugewählte Sprache.
* `theme :String` das ausgewählte theme.

