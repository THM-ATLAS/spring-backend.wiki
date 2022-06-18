# Exercises 

| Request\Rolle                  | Self | Guest | Student | Teacher | Admin | Modul Student | Modul Tutor | Modul Teacher |
| ------------------------------ | ---- | ----- | ------- | ------- | ----- | ------------- | ----------- | ------------- |
| GET /exercises                 |      |       |         |         | X     |               |             |               | 
| GET /exercises/{exerciseID}    |      |       |         |         | X     | X             | X           | X             |
| GET /exercises/user/{userID}   | X    |       |         |         | X     |               |             |               |
| GET /exercises/module/{modID}  |      |       |         |         | X     | X             | X           | X             |
| POST /exercises                |      |       |         |         | X     |               | X           | X             | 
| PUT /exercises                 |      |       |         |         | X     |               | X           | X             | 
| DELETE /exercises/{exerciseID} |      |       |         |         | X     |               | X           | X             | 
| GET /exercises/types           |      |       |         |         | X     |               |             |               | 

# Modules  

| Request\Rolle                             | Self | Guest | Student | Teacher | Admin | Modul Student | Modul Tutor | Modul Teacher |
| ----------------------------------------- | ---- | ----- | ------- | ------- | ----- | ------------- | ----------- | ------------- |
| GET /modules                              |      | X     | X       | X       | X     | X             | X           | X             | 
| GET /modules/{moduleID}                   |      | X     | X       | X       | X     | X             | X           | X             | 
| POST /modules                             |      |       |         | X       | X     |               |             |               | 
| PUT /modules                              |      |       |         |         | X     |               |             | X             | 
| DELETE /modules/{moduleID}                |      |       |         |         | X     |               |             | X             | 
| GET /modules/users/{moduleID}             |      |       |         |         | X     |               | X           | X             | 
| POST /modules/users/{moduleID}            | X    |       |         |         | X     |               |             | X             | 
| POST modules/users/multiple/{moduleID}    |      |       |         |         | X     |               |             | X             | 
| PUT /modules/users/{moduleID}             |      |       |         |         | X     |               |             | X             | 
| DELETE /modules/users/{moduleID}/{userID} | X    |       |         |         | X     |               |             | X             | 
| DELETE /modules/users/{moduleID}          |      |       |         |         | X     |               |             | X             | 

# Ratings 

| Request\Rolle                       | Self | Guest | Student | Teacher | Admin | Modul Student | Modul Tutor | Modul Teacher |
| ----------------------------------- | ---- | ----- | ------- | ------- | ----- | ------------- | ----------- | ------------- |
| GET /ratings/exercises/{exerciseID} |      |       |         |         |       |               |             |               | 
| GET /ratings/users/{userID}         |      |       |         |         |       |               |             |               | 
| GET /ratings/{ratingID}             |      |       |         |         |       |               |             |               | 
| PUT /ratings                        |      |       |         |         |       |               |             |               | 
| POST /ratings                       |      |       |         |         |       |               |             |               | 
| DELETE /ratings/{ratingID}          |      |       |         |         |       |               |             |               | 

# Roles 

| Request\Rolle | Self | Guest | Student | Teacher | Admin | Modul Student | Modul Tutor | Modul Teacher |
| ------------- | ---- | ----- | ------- | ------- | ----- | ------------- | ----------- | ------------- |
| GET /roles    |      |       |         |         |       |               |             |               | 

# Settings

| Request\Rolle          | Self | Guest | Student | Teacher | Admin | Modul Student | Modul Tutor | Modul Teacher |
| ---------------------- | ---- | ----- | ------- | ------- | ----- | ------------- | ----------- | ------------- |
| GET /settings/{userID} |      |       |         |         |       |               |             |               | 
| PUT /settings          |      |       |         |         |       |               |             |               | 

# Submissions 

| Request\Rolle                                          | Self | Guest | Student | Teacher | Admin | Modul Student | Modul Tutor | Modul Teacher |
| ------------------------------------------------------ | ---- | ----- | ------- | ------- | ----- | ------------- | ----------- | ------------- |
| GET /submissions                                       |      |       |         |         |       |               |             |               | 
| GET /exercises/{exerciseID}/submissions                |      |       |         |         |       |               |             |               | 
| GET /users/{userID}/submissions                        |      |       |         |         |       |               |             |               | 
| GET /exercises/{exerciseID}/submissions/{submissionID} |      |       |         |         |       |               |             |               | 
| PUT /submissions                                       |      |       |         |         |       |               |             |               | 
| POST /submissions                                      |      |       |         |         |       |               |             |               | 
| DELETE /submissions/{submissionID}                     |      |       |         |         |       |               |             |               | 

# Tags        

| Request\Rolle                          | Self | Guest | Student | Teacher | Admin | Modul Student | Modul Tutor | Modul Teacher |
| -------------------------------------- | ---- | ----- | ------- | ------- | ----- | ------------- | ----------- | ------------- |                                           
| GET /tags                              |      |       |         |         |       |               |             |               | 
| GET /exercises/{exerciseID}/tags       |      |       |         |         |       |               |             |               | 
| PUT /tags                              |      |       |         |         |       |               |             |               | 
| POST /tags                             |      |       |         |         |       |               |             |               | 
| POST /exercises/{exerciseID}/{tagID}   |      |       |         |         |       |               |             |               | 
| Delete /tags/{tagID}                   |      |       |         |         |       |               |             |               | 
| DELETE /exercises/{exerciseID}/{tagID} |      |       |         |         |       |               |             |               | 


# Users

| Request\Rolle          | Self | Guest | Student | Teacher | Admin | Modul Student | Modul Tutor | Modul Teacher |
| ---------------------- | ---- | ----- | ------- | ------- | ----- | ------------- | ----------- | ------------- |
| GET /users             |      |       |         |         |       |               |             |               | 
| GET /users/me          |      |       |         |         |       |               |             |               | 
| GET /users/{id}        |      |       |         |         |       |               |             |               | 
| PUT /users             |      |       |         |         |       |               |             |               | 
| POST /users            |      |       |         |         |       |               |             |               | 
| POST /users/multiple   |      |       |         |         |       |               |             |               | 
| DELETE /users/{id}     |      |       |         |         |       |               |             |               | 
| DELETE /users/multiple |      |       |         |         |       |               |             |               | 
