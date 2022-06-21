# ApiError
# Exceptions.kt
Liste aller Exceptions mit kurzer Beschreibung sortiert nach Statuscodes

[[src/main/kotlin/com/example/atlasbackend/exception/Exceptions.kt|https://github.com/THM-ATLAS/spring-backend/blob/development/src/main/kotlin/com/example/atlasbackend/exception/Exceptions.kt]]

## [4xx] Client Errors

### [400] Bad Request
`EmptyParameterException` One/multiple requested/posted parameters are empty

`InvalidParameterTypeException` One/multiple requested/posted parameters are invalid types

`InvalidParameterLengthException` One/multiple requested/posted parameters are too long/short


`InvalidExerciseIDException` Invalid Exercise ID when creating exercise

`InvalidModuleIDException` Invalid Module ID when creating module

`InvalidUserIDException` Invalid User ID when creating user

`InvalidSubmissionIDException` Invalid Submission ID when creating submission

`InvalidRatingIDException` Invalid Rating ID when creating rating

`InvalidTagIDException` Invalid Tag ID when creating tag

`InvalidRoleIDException` Invalid Role ID when assigning role


### [401] Unauthorized
`InvalidCredentialsException` Invalid Credentials when trying to log in


# GlobalExceptionhandler