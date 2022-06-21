# ApiError
Die ApiError Klasse bietet das Grundgerüst für einen Error

### Klassenvariablen
* `timestamp` Zeit zu der Error aufgetreten ist
* `code` Error Code
* `status` Errorstatus
* `errors` Error der geworfen wird
* `message` Beschreibung warum Fehler aufgetreten ist


# Exceptions.kt
Liste aller Exceptions mit kurzer Beschreibung sortiert nach Statuscodes

[[src/main/kotlin/com/example/atlasbackend/exception/Exceptions.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/exception/Exceptions.kt]]

## [4xx] Client Errors

### [400] Bad Request
`EmptyParameterException` One/multiple requested/posted parameters are empty

`InvalidParameterTypeException` One/multiple requested/posted parameters are invalid types

`InvalidParameterLengthException` One/multiple requested/posted parameters are too long/short

`Invalid<Class>IDException` Invalid ID when creating <Class> (Must be zero)


### [401] Unauthorized
`InvalidCredentialsException` Invalid Credentials when trying to log in


### [403] Forbidden
`AccessDeniedException` User not allowed to view this page

`NoPermissionToDelete<Class>Exception` User is not allowed to delete this <Class>

`NoPermissionToEdit<Class>Exception` User is not allowed to edit this <Class>

`NoPermissionToModifyTagsException` User is not allowed to create/edit/delete tags

`NoPermissionToModifyExerciseTagsException` User is not allowed to assign/remove tags for this exercise

`NoPermissionToModifyUserRolesException` User is not allowed to assign/remove roles of a user

`NoPermissionToModifyMultipleUsersException` User is not allowed to add/remove multiple users at once

`NoPermissionToModifyAdminException` User is not allowed to modify admins (no one is)

`NoPermissionToAddUserToModuleException` User is not allowed to add this user to module

`NoPermissionToRemoveUserFromModuleException` User is not allowed to remove this user from module

`UserCannotBeAddedToModuleException` User is not allowed to be added to modules

`UserNotInModuleException` User can't be found in module

`SubmissionAfterDeadlineException` Submission was too late

`NoAccessToExerciseException` User doesn't have access to exercise

`UserNeedsToSubmitBeforeRatingException` User didn't enter Submission for this Exercise, can't rate exercise


### [404] Not Found
`PageNotFoundException` Accessed Page doesn't exist

`<Class>NotFoundException` <Class> ID doesn't exist


### [422] Unprocessable Entity
`UnprocessableEntityException` Entity couldn't be processed

`UserAlreadyExistsException` Username already exists in the database


## [5xx] Server Errors

### [500] Internal Server Error

`InternalServerError` Unexpected Server Error

### [501] Not Implemented

`NotYetImplementedException` Method not implemented yet


# GlobalExceptionhandler

Der [GlobalExceptionHandler](https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/exception/GlobalExceptionHandler.kt) implementiert die Error Objekte aus [Exceptions.kt](https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/exception/Exceptions.kt) mit hilfe der [ApiError](https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/exception/ApiError.kt) Klasse

## Aufbau einer Exception
```
@ExceptionHandler(value = [<ExceptionObjekt>::class])
    fun exception(exception: <ExceptionObjekt>): ResponseEntity<ApiError> {
        val err = ApiError(<Statuscode>, HttpStatus.<Status>, "<ExceptionObjekt>", "<Nachricht>")
        return ResponseEntity<ApiError>(err, HttpStatus.<Statuscode>)
    }
```

