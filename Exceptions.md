
The ApiError class provides the basic framework for an error

### Class variables
* `timestamp` Time at which Error occurred
* `code` Error code
* `status` Error status
* `errors` Error that is thrown
* `message` Description why error occurred


# exceptions.kt
List of all exceptions with short description sorted by status codes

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

[[src/main/kotlin/com/example/atlasbackend/exception/Exceptions.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/exception/Exceptions.kt]]

# GlobalExceptionHandler

The [GlobalExceptionHandler](https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/exception/GlobalExceptionHandler.kt) implements the error objects from [Exceptions.kt](https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/exception/Exceptions.kt) using the [ApiError](https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/exception/ApiError.kt) class

## Structure of an exception
```
@ExceptionHandler(value = [<ExceptionObject>::class])
    fun exception(exception: <ExceptionObject>): ResponseEntity<ApiError> {
        val err = ApiError(<statuscode>, HttpStatus.<status>, "<ExceptionObject>", "<message>")
        return ResponseEntity<ApiError>(err, HttpStatus.<statuscode>)
    }
```

