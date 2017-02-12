
# INTRODUCTION TO SERVICE DESIGN AND ENGINEERING
# FINAL PROJECT
# ## Local Database

The local database was implemented using SQLite. It is a light relational database management system. SQLite does not need a database service, but it is embedded into the application. Interacts directly with the local SQLite database and creates the classes for all the tables. Mainly this service includes persistence and retrieval related tasks. It was developed using SOAP web protocol.

Heroku link @ https://localdata.herokuapp.com/ws/people?wsdl

## SOAP SERVICES
* createPerson
* getPeopleList
* readMeasureTypes
* readPerson
* readMeasureHistoryId
* updatePersonHealthMeasureHistory
* deletePerson
* updateGoal
* readPersonHistory
* getGoalsList
