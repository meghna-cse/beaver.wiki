# Prototype
Tool used: MockFlow

## HomePage
![HomePage](https://github.com/meghna-cse/beaver/assets/24985713/650a89ed-5003-4504-a1d6-aef715c12c1f)
## Academic Program
![AcademicProgram](https://github.com/meghna-cse/beaver/assets/24985713/246a0f5f-1d98-476d-b822-ad1d3a442a51)
## Courses Page
![CoursesPage](https://github.com/meghna-cse/beaver/assets/24985713/378f0366-f303-4228-8ab0-c52d722f1421)
## Exams Page
![ExamsPage](https://github.com/meghna-cse/beaver/assets/24985713/d2bb7ac9-3027-4f7f-8bf8-8b90b0d39a98)
## Feedback
![Feedback](https://github.com/meghna-cse/beaver/assets/24985713/48f88665-a68b-4f8a-8ba0-43a966a874ac)
## Chat
![Chat](https://github.com/meghna-cse/beaver/assets/24985713/f586d35e-506a-44e4-848a-1fa35fb7280a)
## Performance Analytics
![ReportingAnalytics](https://github.com/meghna-cse/beaver/assets/24985713/b8fb3918-feea-4a18-9732-5d113dada784)
## Login
![SignIn](https://github.com/meghna-cse/beaver/assets/24985713/d4d3e915-8a75-449e-a9ca-1e8126524f93)
## User Accounts
![UserAccounts](https://github.com/meghna-cse/beaver/assets/24985713/35a2aa6e-14c0-45a7-9f90-0658a435064e)


# ERD and Schema

The system is intended to be a web application on which users can access and utilize accordingly. There are various entities for whom the system is built for, i.e the student, admin, quality assurance officer, etc. The details for the various entities who will be using the system are captured in the users table, with the distinguishing role details defined by the role id.
A user can have only one role, and a role can be held by many users, constituting a one-to-many relationship between the two entities. The details for the roles are detailed in the user_roles table. 
In the design of the course entity and ensuing relationships, a course has only one instructor, but an instructor can be assigned to multiple courses. Moreover, each course has course exams that are outlined for the continual assessment of the students. A course must have an exam, and can have multiple exams, on the other hand, an exam can be shared among multiple courses resulting in a many-to-many relationship between the two entities.
Each course and exam have objectives tied to it, whereby, an objective can be shared amongst multiple courses/exams, and a course/exam can have multiple objectives, resulting in a many-to-many relationship between the two instances of the entities, i.e between objectives entity and exam, and between objectives entity and course.
A student is a user, but not every user is a student, owing to the definition of roles for users. A student is able to undertake an examination and have their score recorded for a given exam. Normally, a student can do multiple exams, and an exam is done by multiple students. This constitutes a many-to-many relationship between the users table and student performance table.

For all the tables within the system, default columns will be set up to ensure proper auditing of records and ensure records can be retrieved in case of accidental loss. Some of these columns include:
1.	created_at : details the time the record was created.
2.	updated _at: details the time the record was updated.
3.	deleted_at: details the time the record was deleted. These columns help in ensuring records are maintained within the system even after deletion, imagine the ‘trash’ concept in most modern devices. 


## ERD
![ERD](https://github.com/meghna-cse/beaver/assets/24985713/d8b1e861-88d8-4d90-b287-deb065ec9357)
## Schema
![schema](https://github.com/meghna-cse/beaver/assets/24985713/6bbbe15f-7ec5-4db2-bda0-d96f2e798d44)