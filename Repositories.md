# Überblick
Die Repositories ermöglichen eine Kommunikation mit der Datenbank.

Das Repository muss mit der Annotation `@Repository` gekennzeichnet werden.

## Path 
[[src/main/kotlin/com/example/atlasbackend/repository|https://github.com/THM-ATLAS/spring-backend/tree/development/src/main/kotlin/com/example/atlasbackend/repository]]

# unsere Repositories
Unsere Repositories erben von CrudRepository, wodurch sie schon einige einfache Funktionen anbieten. 

Um weitere Funktionen zu ermöglichen, kann man Funktionen mit der Annotation `@Query("...")` eine Query angeben, welche dann auf der Datenbank ausgeführt wird und Daten zurückgibt. Falls die Query Daten verändert, wie zB. INSERT, UPDATE, DELETE muss zusätzlich die Annotation `@Modifying` angegeben werden.

Um Parameter an die Query weiterzugeben, muss man in den Funktionsargumenten die Annotation `@Param("name")` mit Parameternamen angeben und kann diese dann in der Query mit `:name` benutzen

## ExerciseRepository
[[src/main/kotlin/com/example/atlasbackend/repository/ExerciseRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/ExerciseRepository.kt]]


## ExerciseTypeRepository
[[src/main/kotlin/com/example/atlasbackend/repository/ExerciseTypeRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/ExerciseTypeRepository.kt]]

## ModuleRepository
[[src/main/kotlin/com/example/atlasbackend/repository/ModuleRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/ModuleRepository.kt]]

## RatingRepository
[[src/main/kotlin/com/example/atlasbackend/repository/RatingRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/RatingRepository.kt]]

## RoleRepository
[[src/main/kotlin/com/example/atlasbackend/repository/RoleRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/RoleRepository.kt]]

## SettingsRepository
[[src/main/kotlin/com/example/atlasbackend/repository/SettingsRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/SettingsRepository.kt]]

## SubmissionRepository
[[src/main/kotlin/com/example/atlasbackend/repository/SubmissionRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/SubmissionRepository.kt]]

## TagRepository
[[src/main/kotlin/com/example/atlasbackend/repository/TagRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/TagRepository.kt]]

## UserRepository
[[src/main/kotlin/com/example/atlasbackend/repository/UserRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/UserRepository.kt]]
