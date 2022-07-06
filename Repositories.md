# Overview
The repositories allow communication with the database.

The repository must be marked with the annotation '@Repository'.

## Path
[[src/main/kotlin/com/example/atlasbackend/repository|https://github.com/THM-ATLAS/spring-backend/tree/development/src/main/kotlin/com/example/atlasbackend/repository]]

# Our repositories
Our repositories inherit from `CrudRepository`, which means they already provide some basic functionality. 

To enable more functions, you can specify functions with the annotation `@Query("...")` a query, which is then executed on the database and returns data. If the query modifies data, such as INSERT, UPDATE, DELETE, the annotation `@Modifying` must also be specified.

To pass parameters to the query, you must specify the annotation `@Param("name")` with parameter names in the function arguments and then you can use them in the query with `:name`

## ExerciseRepository
### Path
[[src/main/kotlin/com/example/atlasbackend/repository/ExerciseRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/ExerciseRepository.kt]]

### functions
* `getExercisesByModule` returns all exercises of the module , with input of the id of a module.
* `getExercisesByUser` returns all exercises to which a user has access, with input of the id of a user.
* `getModuleByExercise` returnsthe module to which a exercises belongs, with input of the id of a task.
* `loadPage` returns a page of all exercises, with the input of a page-size and an offset. 
* `getExercisesByUserByPage` like getExercisesByUser but only returns a page of all tasks to which a user has access, with the input of a page-size and an offset.
* `getExercisesByModuleByPage` like getExercisesByModule but only returns a page of all exercises of the module, with the input of a page-size and an offset.

## ExerciseTypeRepository
### Path
[[src/main/kotlin/com/example/atlasbackend/repository/ExerciseTypeRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/ExerciseTypeRepository.kt]]

### functions
* `getExerciseTypeName` returns the name of a type, with input of the id of the type.
* `getExerciseTypeID` returns the id of a type, with input of the name of a type.

## ModuleRepository
### Path
[[src/main/kotlin/com/example/atlasbackend/repository/ModuleRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/ModuleRepository.kt]]

### functions
* `addUser` adds a user with a role to a module, with the input of the id of the user module and role. 
* `getUsersByModule` returns all users of the module, with the input of the id of the module.
* `getModuleRoleByUser` returns the role the user has in the module, with the input of the id of the user and module.
* `updateUserModuleRole` edits the role of a user in a module, with the input of the id of the role user and module.
* `removeUser` removes a user from a module, with the input of the id of the user and module.
* `loadPage` returns a page of all modules, with the input of a page-size and an offset.

## RatingRepository
### Path
[[src/main/kotlin/com/example/atlasbackend/repository/RatingRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/RatingRepository.kt]]

### functions
* `getByExerciseId` returns all the ratings of the task with the input of the id of the task.
* `getByUserId` returns all the assessment of the user, with the input of the id of the user.
* `averageExerciseRating` returns the average rating of the task, with the input ofthe Id of the task.

## RoleRepository
### Path
[[src/main/kotlin/com/example/atlasbackend/repository/RoleRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/RoleRepository.kt]]

### functions
* `getRolesByUser` returns all the roles the user has, with the input of the id of the user.
* `giveRole` adds a role to the user, with the input of the id of the user and the role.
* `removeRole` removes the role of a user, with the input of the id of the user and the role.

## SettingsRepository
### Path
[[src/main/kotlin/com/example/atlasbackend/repository/SettingsRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/SettingsRepository.kt]]

### functions
* `createSettings` creates the settings of a user, with the input of the id of the user.

## SubmissionRepository
### Path
[[src/main/kotlin/com/example/atlasbackend/repository/SubmissionRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/SubmissionRepository.kt]]

### functions
* `getSubmissionsByExercise` returns all submissions of a task, with the input the id of the task.
* `getSubmissionsByUser` returns all submissions of a user, with the input of the id of a user.
 
## TagRepository
### path
[[src/main/kotlin/com/example/atlasbackend/repository/TagRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/TagRepository.kt]]

### Fuctions
* `getExerciseTags` returns all tags of an exercise, with the input of the id of the exercise.
* `addExerciseTag` adds a tag to an exercise, with the input of the id of the exercise and the tag.
* `removeExerciseTag` removes a tag from a exercise, with the input ofthe exercise id and the tag.
* `getModuleTags` returns all tags of a Module, with the input of the id of the module. 
* `addModuleTag` adds a tag to a Module, with the input of the id of tag and module.
* `removeModuleTag` remove a tog of a Module, with the input the id of tag and module.


## UserRepository
### Path
[[src/main/kotlin/com/example/atlasbackend/repository/UserRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/UserRepository.kt]]

### functions
* `testForUser` returns the list of all users with this name, with the input of a username.
* `getPassword` returns the value of the user's password, with the input of a username.
* `addPassword` processes the password of a user, with the input of a username and password.
* `loadPage` returns a page of all users, with the input of a page-size and an offset.

## Iconrepository
### Path
[[src/main/kotlin/com/example/atlasbackend/repository/IconRepository.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/repository/IconRepository.kt]]



