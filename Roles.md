# Role types 

## Global roles
Roles assigned to a user on the whole page

Several roles can be assigned to a user

## Local roles
Roles assigned to a user and a module

In a module a user can have only one role

Users can be added to a module only by teachers of the module.

Users should be able to register themselves later, such as in Moodle depending on the module settings also with password

# Guest ID = 5

## Global 
For users who cannot / do not want to register with the THM user ID.

Manually registered users will be assigned the role Guest

Can only see Public / Public tasks in modules

# Student ID = 4

## Global
For students of the THM. 

Login via LDAP with user ID and same password as THM mail.

Student role is assigned to students when they first log in 

Can enroll in modules to see private assignments

## Module
Regardless of global role, anyone assigned to a module will be assigned the Student role

Can create submissions to assignments


# Tutor ID = 3

## Local (ONLY)
Role can be assigned to student by module's teacher

Role can be removed by Teacher of the module

Permissions in the module depend on the module settings

# Teacher ID = 2

## Global
For teachers of the THM.

Login via LDAP with user ID and same password as THM mail.

Role is assigned at first login

Can create modules

## Module
Role can be assigned by Teacher of module to local students or tutors
Role can be removed by admin 
Can edit module settings 
Can create tasks in modules

# Admin ID = 1

## Global (ONLY)
Role can be added to users via database or by other admin

Can add Global roles to other users 

Can join all modules and edit module settings