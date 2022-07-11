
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

`IconInUseException` Icon still in use, cannot be deleted

### [401] Unauthorized
`InvalidCredentialsException` Invalid Credentials when trying to log in


### [403] Forbidden
`AccessDeniedException` User not allowed to view this page

`NoPermissionToDelete<Class>Exception` User is not allowed to delete this <Class>

`NoPermissionToEdit<Class>Exception` User is not allowed to edit this <Class>

`NoPermissionToModify<Class>Exception` User is not allowed to create/edit/delete >Class>

`NoPermissionToAddUserToModuleException` User is not allowed to add this user to module

`NoPermissionToRemoveUserFromModuleException` User is not allowed to remove this user from module

`UserCannotBeAddedToModuleException` User is not allowed to be added to modules

`UserNotInModuleException` User can't be found in module

`SubmissionAfterDeadlineException` Submission was too late

`NoAccessToExerciseException` User doesn't have access to exercise

`UserNeedsToSubmitBeforeRatingException` User didn't enter submission for this exercise, can't rate exercise

`NoPermissionToPostNotificationException` User has no Permission to send this notification

`NoPermissionToRemoveNotificationRelationException` User has no Permission remove this Notification for this user

`NoPermissionToCreateIconException` Only Admins can create new Icons

`NoPermissionToMarkAsReadException` Users may only mark their own notifications as read


### [404] Not Found
`PageNotFoundException` Accessed Page doesn't exist

`<Class>NotFoundException` <Class> ID doesn't exist


### [422] Unprocessable Entity
`UnprocessableEntityException` Entity couldn't be processed

`UserAlreadyExistsException` Username already exists in the database

`SubmissionAlreadyExistsException` User already submitted to that task

`WrongSubmissionTypeException` Exercise Type and submission types have to match. The submission type given inside the submission and the actually given type have to match

`QuestionDoesNotBelongToExerciseException` Question given to a wrong task

`AnswerDoesNotBelongToQuestionException` Answer was given to a false question

`ExerciseMustIncludeMcSchemeException` Exercises with mc type must include a mc scheme

`ReservedLdapUsernameException` The submitted username is reserved for LDAP users

`BadPasswordException` The submitted password does not meet the required criteria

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

