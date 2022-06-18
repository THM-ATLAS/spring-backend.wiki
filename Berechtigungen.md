# Exercises 

| Request\Rolle                  | Me | Guest | student | Teacher | Admin | modul student | modul tutor | modul teacher |
| ------------------------------ | -- | ----- | ------- | ------- | ----- | ------------- | ----------- | ------------- |
| GET /exercises                 |    |       |                   |       |               |             |               | 
| GET /exercises/{exerciseID}    |    |       |                   |       |               |             |               | 
| GET /exercises/user/{userID}   |    |       |                   |       |               |             |               | 
| GET /exercises/module/{modID}  |    |       |                   |       |               |             |               | 
| POST /exercises                |    |       |                   |       |               |             |               | 
| PUT /exercises                 |    |       |                   |       |               |             |               | 
| DELETE /exercises/{exerciseID} |    |       |                   |       |               |             |               | 

# Modules  

| Request\Rolle                             | Me | Guest | student | Teacher | Admin | modul student | modul tutor | modul teacher |
| ----------------------------------------- | -- | ----- | ------- | ------- | ----- | ------------- | ----------- | ------------- |
| GET /modules                              |    |       |                   |       |               |             |               | 
| GET /modules/{moduleID}                   |    |       |                   |       |               |             |               | 
| POST /modules                             |    |       |                   |       |               |             |               | 
| PUT /modules                              |    |       |                   |       |               |             |               | 
| DELETE /modules/{moduleID}                |    |       |                   |       |               |             |               | 
| GET /modules/users/{moduleID}             |    |       |                   |       |               |             |               | 
| POST /modules/users/{moduleID}            |    |       |                   |       |               |             |               | 
| POST modules/users/multiple/{moduleID}    |    |       |                   |       |               |             |               | 
| PUT /modules/users/{moduleID}             |    |       |                   |       |               |             |               | 
| DELETE /modules/users/{moduleID}/{userID} |    |       |                   |       |               |             |               | 
| DELETE /modules/users/{moduleID}          |    |       |                   |       |               |             |               | 

# Ratings 

| Request\Rolle                       | Me | Guest | student | Teacher | Admin | modul student | modul tutor | modul teacher |
| ----------------------------------- | -- | ----- | ------- | ------- | ----- | ------------- | ----------- | ------------- |
| GET /ratings/exercises/{exerciseID} |    |       |                   |       |               |             |               | 
| GET /ratings/users/{userID}         |    |       |                   |       |               |             |               | 
| GET /ratings/{ratingID}             |    |       |                   |       |               |             |               | 
| PUT /ratings                        |    |       |                   |       |               |             |               | 
| POST /ratings                       |    |       |                   |       |               |             |               | 
| DELETE /ratings/{ratingID}          |    |       |                   |       |               |             |               | 

# Roles 

| Request\Rolle | Me | Guest | student | Teacher | Admin | modul student | modul tutor | modul teacher |
| ------------- | -- | ----- | ------- | ------- | ----- | ------------- | ----------- | ------------- |
| GET /roles    |    |       |                   |       |               |             |               | 

# Settings

| Request\Rolle          | Me | Guest | student | Teacher | Admin | modul student | modul tutor | modul teacher |
| ---------------------- | -- | ----- | ------- | ------- | ----- | ------------- | ----------- | ------------- |
| GET /settings/{userID} |    |       |                   |       |               |             |               | 
| PUT /settings          |    |       |                   |       |               |             |               | 

# Submissions 

| Request\Rolle                                          | Me | Guest | student | Teacher | Admin | modul student | modul tutor | modul teacher |
| ------------------------------------------------------ | -- | ----- | ------- | ------- | ----- | ------------- | ----------- | ------------- |
| GET /submissions                                       |    |       |                   |       |               |             |               | 
| GET /exercises/{exerciseID}/submissions                |    |       |                   |       |               |             |               | 
| GET /users/{userID}/submissions                        |    |       |                   |       |               |             |               | 
| GET /exercises/{exerciseID}/submissions/{submissionID} |    |       |                   |       |               |             |               | 
| PUT /submissions                                       |    |       |                   |       |               |             |               | 
| POST /submissions                                      |    |       |                   |       |               |             |               | 
| DELETE /submissions/{submissionID}                     |    |       |                   |       |               |             |               | 

# Tags        

| Request\Rolle                          | Me | Guest | student | Teacher | Admin | modul student | modul tutor | modul teacher |
| -------------------------------------- | -- | ----- | ------- | ------- | ----- | ------------- | ----------- | ------------- |                                           
| GET /tags                              |    |       |                   |       |               |             |               | 
| GET /exercises/{exerciseID}/tags       |    |       |                   |       |               |             |               | 
| PUT /tags                              |    |       |                   |       |               |             |               | 
| POST /tags                             |    |       |                   |       |               |             |               | 
| POST /exercises/{exerciseID}/{tagID}   |    |       |                   |       |               |             |               | 
| Delete /tags/{tagID}                   |    |       |                   |       |               |             |               | 
| DELETE /exercises/{exerciseID}/{tagID} |    |       |                   |       |               |             |               | 


# Users

| Request\Rolle          | Me | Guest | student | Teacher | Admin | modul student | modul tutor | modul teacher |
| ---------------------- | -- | ----- | ------- | ------- | ----- | ------------- | ----------- | ------------- |
| GET /users             |    |       |                   |       |               |             |               | 
| GET /users/me          |    |       |                   |       |               |             |               | 
| GET /users/{id}        |    |       |                   |       |               |             |               | 
| PUT /users             |    |       |                   |       |               |             |               | 
| POST /users            |    |       |                   |       |               |             |               | 
| POST /users/multiple   |    |       |                   |       |               |             |               | 
| DELETE /users/{id}     |    |       |                   |       |               |             |               | 
| DELETE /users/multiple |    |       |                   |       |               |             |               | 
