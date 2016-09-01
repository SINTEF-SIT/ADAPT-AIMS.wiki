# Welcome to the ADAPT-AIMS wiki!

## About ADAPT
ADAPT is a research project conducted by SINTEF and NTNU, and its aim is to investigate how ICT can be used to help senior citizens who are in risk of falling. Read more [here](https://www.sintef.no/en/projects/adapt/).

## About AIMS
The AIMS system is a web-based system that uses data collected from a wearable movement sensor (accelerometer, gyroscope and compass), which can say something about the user's risk of falling. The user wears the sensor for a certain period of time, and the sensor data is then collected (this might be done automatically in a future version of the system) and values based on the sensor data are entered into the system. An overview of the system is shown in the image below.

![AIMS overview](http://vavit.no/adapt-staging/wiki/overview.png)

## Indexes
The sensor data is used to produce three different indexes, that can tell us something about the physical status of the user.

### Mobility index
The mobility index (MI) is a representation of the _quality_ of the user's movements. This will hopefully be a good indicator of the user's risk of falling (this is mainly what the researchers at NTNU aims to find out). The rate at which the MI changes can vary greatly from user to user: some might see changes after weeks or even days, while others might not see changes after several months.

### Balance index
The balance index (BI) shows the current balance of the user. This indicator is similar to the mobility index, but this value may be udated more frequently.

### Activity index
The activity index (AI) indicates how physically active the user has been (e.g. how many steps the user has taken). This can be used to motivate the user to be more physically active. This index is fairly easy to understand, and the user can see immediate results from after being physically active. However, there is not always a correlation between the amount of physical activity and the user's balance (i.e. risk of falling), so it is important not to focus solely on this index.

## User interfaces
The system presents two different user interfaces, based on whether the user is an expert user or a senior user. Both views are built as a webapp using jQuery Mobile, and will thus work on both mobile devices and computers.

### Senior view

![Senior user view](http://vavit.no/adapt-staging/wiki/seniorview.png)

Senior users are presented with a single page, containing charts and an image to represent the current mobility index (see image above).

* On the top of the page, a **gauge chart** represents the user's mobility index. This chart updates whenever the MI value changes in the database.
* The middle chart presents the changes to the balance index the last month.
* The bottom chart presents the changes to the activity index the last month.
* The green box near the bottom of the page presents feedback messages created by expert users for this particular senior user. In future updates, these feedback messages might be generalized and picked automatically based on sensor data. There are two kinds of feedback messages: activity and balance feedback, which are presented separately.
* The footer at the bottom of the page presents the name of the logged in user, the time since the last change in the data cencerning this user, and a button that takes the user to the settings view.

The page is built so that all the elements should fit to the screen, to prevent the need for scrolling. The user should not need to interact with the system at all after logging in, except for opening the settings view.

The Settings page currently only holds a back button and a log out button, but more will likely be added here in the future.

### Expert view

#### Main page

![Expert main view](http://vavit.no/adapt-staging/wiki/expert-main.png)

When an expert user logges in, the first page presents an overview of all senior users assigned to this expert user, including their age and mobility index. There is also a search field to quickly find a  specific user, and a button to create a new senior user.

#### User detail page


![Expert user detail view](http://vavit.no/adapt-staging/wiki/expert-userdetail.png)

The user detail view presents a table with all the information registered about the senior user, a set of buttons, and charts presenting the mobility, balance and activity indexes over time.

The buttons lead to the following pages:

* **Register new mobility index**: A form for entering the date and value of a new mobility index.
* **Register new balance index**: A file upload form for uploading a CSV file with balance indexes. Can also hit a button to be taken to another form for entering each value manually.
* **Register new activity index**: Same as the page described above, but for activity indexes.
* **Create/edit feedback**: A page that presents the current and past feedback messages (if any) for the two categories _activity_ and _balance_ feedback, and a text field for each of the categories to entering a new feedback message.
* **Edit user data**: A form with fields for each of the editable attributes for the senior user.
* **Delete user**: Opens a dialog, asking the user to confirm the action. A senior user and the associated data is not deleted from the database, but is marked as inactive, and will not be displayed to any expert user until it is reactivated by an administrator.

## Database structure

![ER diagram](http://vavit.no/adapt-staging/wiki/er.png)

The AIMS database is comprised of several tables, as illustrated in the image above. Some of these are currently not in use, but might be utilized in future versions. Each table is described in detail in the subsections below.

### _Users_ table
| Name | Type | Null | PK | FK |
| --- | --- | --- | --- | --- |
| userID | int(11) | No | * | |
| username | varbinary(44) | No | | |
| password | varchar(34) | No | | |
| firstName | varbinary(44) | No | | |
| lastName | varbinary(44) | No | | |

The _Users_ table stores general information about users of the system. Data about both senior and expert users is stored here. The passwords are hashed and the username, first name and last name of each user is encrypted.

### _ExpertUsers_ table
| Name | Type | Null | PK | FK |
| --- | --- | --- | --- | --- |
| userID | int(11) | No | * | Users.userID |
This table lists the expert users of the system. Currently, no information other than what is stored in the _Users_ table is stored about expert users, but this might be added in the future.

### _SeniorUsers_ table
| Name | Type | Null | PK | FK |
| --- | --- | --- | --- | --- |
| userID | int(11) | No | * | Users.userID |
| address | varbinary(100) | Yes | | |
| zipCode | varbinary(44) | Yes | | |
| city | varbinary(44) | Yes | | |
| email | varbinary(100) | Yes | | |
| phoneNumber | varbinary(44) | Yes | | |
| isMale | bit(1) | No | | |
| weight | smallint(5) | Yes | | |
| height | smallint(5) | Yes | | |
| usesWalkingAid | bit(1) | Yes | | |
| numFalls3Mths | tinyint(3) | Yes | | |
| numFalls12Mths | tinyint(3) | Yes | | |
| livingIndependently | bit(1) | Yes | | |
| dateJoinedAdapt | date | Yes | | |
| birthDate | varbinary(44) | No | | |
| active | bit(1) | No | | |
| showPersonalizedAIFeedback | bit(1) | No | | |
| showPersonalizedBIFeedback | bit(1) | No | | |
| comment | varbinary(1000) | Yes | | |
| hasAccessedSystem | bit(1) | No | | |
| AIChartLineValue | double(4,3) | No | | |
| BIThresholdLower | double(4,3) | No | | |
| BIThresholdUpper | double(4,3) | No | | |

This is an extensive table including many details about each senior user. Note that many of the fields are not required. The fields address, zipCode, city, phoneNumber, birthDate and comment are encrypted.
If a user is set to active=0, the user will not be visible in the system, and will appear to be deleted, but user data will not be deleted from the database.
The fields _showPersonalizedAIFeedback_ and _showPersonalizedBIFeedback_ toggles whether the feedback messages displayed to the senior user are personalized messages created only for this senior user, or default messages based on the AI/BI values.
The _hasAccessedSystem_ field is set to 1 when the senior user accesses the system for the first time. A tutorial video is automatically displayed, but only the first time the system is accessed.

### _Admin_ table
| Name | Type | Null | PK | FK |
| --- | --- | --- | --- | --- |
| userID | int(1) | No | * | |
| adminPassword | varchar(34) | No | | |

A separate table not linked to any other table in the database. Stores the password for the administrator user. UserID for the admin user is 0.


### _ExpertSeniorLink_ table
| Name | Type | Null | PK | FK |
| --- | --- | --- | --- | --- |
| expertUserID | int(11) | No | * | ExpertUsers.userID |
| seniorUserID | int(11) | No | * | SeniorUsers.userID |

This table links expert users to senior users. An expert user does not nessecarily have access to every senior user - the senior users could be split into groups and assigned to different expert users. Thus, only senior users that are linked in this table are displayed for a certain expert user.

### _MobilityIndexes_ table
| Name | Type | Null | PK | FK |
| --- | --- | --- | --- | --- |
| mobilityIndexID | int(11) | No | * | |
| userID | int(11) | No | | SeniorUsers.userID |
| timeCalculated | datetime | No | | |
| timeDataCollected | date | No | | |
| value | decimal(4,3) | No | | |

All mobility indexes registered are stored here. _timeDataCollected_ means when the data was recorded by the sensor, while the _timeCalculated_ is when the value is stored in the database.

### _BalanceIndexes_ table
| Name | Type | Null | PK | FK |
| --- | --- | --- | --- | --- |
| balanceIndexID | int(11) | No | * | |
| userID | int(11) | No | | SeniorUsers.userID |
| timeCalculated | datetime | No | | |
| timeDataCollected | date | No | | |
| value | double(4,3) | No | | |

Very similar to the _MobilityIndexes_ table, but stores balance indexes.

### _ActivityIndexes_ table
| Name | Type | Null | PK | FK |
| --- | --- | --- | --- | --- |
| activityIndexID | int(11) | No | * | |
| userID | int(11) | No | | SeniorUsers.userID |
| timeCalculated | datetime | No | | |
| timeDataCollected | date | No | | |
| value | mediumint(9) | No | | |

Very similar to the _MobilityIndexes_ table, but stores activity indexes.

### _FeedbackMsgDefault_ table
| Name | Type | Null | PK | FK |
| --- | --- | --- | --- | --- |
| msgID | int(11) | No | * | |
| feedbackText | varbinary(1000) | No | | |
| category | int(1) | No | | |
| idx | int(1) | No | | |
| exerciseID | int(11) | Yes | | Exercises.exerciseID |

Stores default feedback messages that is displayed to senior users based on their current AI and BI value. The _category_ field says whether the message is connected to the user's physical activity (category=0) or balance (category=1), and the _idx_ field corresponds to the AI/BI value.

### _FeedbackMsgCustom_ table
| Name | Type | Null | PK | FK |
| --- | --- | --- | --- | --- |
| msgID | int(11) | No | * | |
| userID | int(11) | No | | SeniorUsers.userID |
| feedbackText | varbinary(1000) | No | | |
| timeCreated | datetime | No | | |
| category | int(1) | No | | |
| exerciseID | int(11) | Yes | | Exercises.exerciseID |

Similar to _FeedbackMsgDefault_, but stores personalized feedback messages (i.e. not default messages displayed based on sensor data) created for a certain senior user. The _category_ field says whether the message is connected to the user's physical activity (category=0) or balance (category=1). 

### _Exercises_ table
| Name | Type | Null | PK | FK |
| --- | --- | --- | --- | --- |
| exerciseID | int(11) | No | * | |
| isBalanceExercise | int(1) | No | | |
| title | varchar(50) | No | | |
| imgFilename | varchar(50) | Yes | | |
| textPreList | varchar(500) | Yes | | |
| textList | varchar(1000) | Yes | | |
| textPostList | varchar(200) | Yes | | |
| textPostListBold | varchar(200) | Yes | | |

Stores data about physical exercises that can be suggested and presented to a senior user. These exercises can be linked to both personalized and default feedback messages. The isBalanceExercise_ field is set to 1 when the aim of the exercise is to improve balance, and 0 when it aims to stimulate physical activity. Activity exercises can be linked to activity feedback, and a balance exercise can be linked to balance feedback.

### Tables currently not in use:
* _FriendLink_: Links two senior users to store a friendship. Registering friends has been discussed as a possible future social feature of the system.
* _Sensors_: Stores information about the sensor unit(s) used by a certain senior user. Needs to be used if data is to be collected over the internet from the sensor units in the future.
* _Measurements_: Stores the raw sensor data collected from the sensor. Needs to be used if data is to be collected over the internet from the sensor units in the future.

## REST API
Database communication is done through a REST API written in PHP.

For all endpoints that fetches, adds, or edits data about a specific user, a check is run to ensure that the user sending the request is either the senior user in question (if senior users have access to this endpoint), or an expert user with permission to administer the data for this senior user.

JSON Web Tokens (JWT) are used to authenticate API calls. These are generated when a user logs in, and are included in every request. The userID is extracted from the token, and a new token is generated using the secret key. If the tokens do not match, the API will not return any data.

Below is an overview of the API endpoints, followed by a detailed description of each endpoint.

### Endpoint overview
| HTTP request type | Name |
| --- | --- |
| GET | activityIdx.php |
| POST | activityIdx.php |
| PUT | activityIdx.php |
| GET | balanceIdx.php |
| POST | balanceIdx.php |
| PUT | balanceIdx.php |
| GET | exercises.php |
| GET | expertUserOverview.php |
| GET | feedback.php |
| GET | feedbackCustom.php |
| POST | feedbackCustom.php |
| PUT | feedbackCustom.php |
| DELETE | feedbackCustom.php |
| GET | feedbackDefault.php |
| PUT | feedbackDefault.php |
| PUT | hasAccessedSystem.php |
| GET | mobilityIdx.php |
| POST | mobilityIdx.php |
| PUT | mobilityIdx.php |
| GET | newestChangeTime.php |
| PUT | seniorUserActiveStatus.php |
| GET | seniorUserData.php |
| POST | seniorUserData.php |
| PUT | seniorUserData.php |
| GET | seniorUserOverview.php |

### GET

#### GET - activityIdx.php
Gets all registered activity index values for a given senior user. If the _getNewest_ parameter is set, only the most recent value is returned.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| seniorUserID | GET | Yes |
| getNewest | GET | No |

##### Return data
Array:
* value
* timeDataCollected
* timeCalculated


#### GET - balanceIdx.php
Gets all registered balance index values for a given senior user. If the _getNewest_ parameter is set, only the most recent value is returned.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| seniorUserID | GET | Yes |
| getNewest | GET | No |

##### Return data
Array:
* value
* timeDataCollected
* timeCalculated


#### GET - exercises.php
Fetches data about all physical exercises stored in the database.

##### Request parameters
None.

##### Return data
* exerciseID
* title
* imgFilename
* textPreList
* textList
* textPostList
* textPostListBold


#### GET - expertUserOverview.php
Returns all expert users when requested by the admin user.

##### Request parameters
None.

##### Return data
* userID
* username
* firstName
* lastName
* Array: seniorUserID

#### GET - feedback.php
Gets the current AI or BI feedback message for a given senior user. Depending on the _showPersonalizedAIFeedback_/_showPersonalizedBIFeedback_ in the _SeniorUsers_ table, the message is either default or personalized.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| seniorUserID | GET | Yes |
| category | GET | Yes |
| idx | GET | Yes |

##### Return data
* feedbackText
* timeCreated _(if custom msg)_
* msgID _(if default msg)_
* idx _(if default msg)_
* category
* exerciseID
* title
* imgFilename
* textPreList
* textList
* textPostList
* textPostListBold


#### GET - feedbackCustom.php
Gets all personalized feedback messages and linked exercises (if any) for a given senior user.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| seniorUserID | GET | Yes |

##### Return data
Array:
* feedbackText
* timeCreated
* category
* exerciseID
* title
* imgFilename
* textPreList
* textList
* textPostList
* textPostListBold


#### GET - feedbackDefault.php
Gets all default feedback messages and linked exercises (if any).

##### Request parameters
None.

##### Return data
Array:
* msgID
* feedbackText
* category
* idx
* exerciseID
* title
* imgFilename
* textPreList
* textList
* textPostList
* textPostListBold


#### GET - mobilityIdx.php
Gets all registered mobility index values for a given senior user. If the _getNewest_ parameter is set, only the most recent value is returned.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| seniorUserID | GET | Yes |
| getNewest | GET | No |

##### Return data
Array:
* MobilityIndexes.mobilityIndexID
* MobilityIndexes.value
* MobilityIndexes.timeDataCollected
* MobilityIndexes.timeCalculated


#### GET - newestChangeTime.php
Gets the most recent time when either the MobilityIndexes, ActivityIndexes, BalanceIndexes or FeedbackMsgCustom tables were edited.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| seniorUserID | GET | Yes |

##### Return data
* timeCalculated


#### GET - seniorUserData.php
Gets detailed information about a given senior user.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| seniorUserID | GET | Yes |

##### Return data
* firstName
* lastName
* username
* userID
* address
* zipCode
* city
* email
* phoneNumber
* isMale
* weight
* height
* usesWalkingAid
* numFalls3Mths
* numFalls12Mths
* livingIndependently
* dateJoinedAdapt
* birthDate
* active
* showPersonalizedAIFeedback
* showPersonalizedBIFeedback
* comment
* hasAccessedSystem


#### GET - seniorUserOverview.php
Gets basic information about the senior users that a given expert user has access to. If accessed by the admin user, all senior users are returned.

##### Request parameters
None (userID of expert user is extracted from the token).

##### Return data
* Users.userID
* Users.firstName
* Users.lastName
* SeniorUsers.birthDate
* MobilityIndexes.value[1]

[1]: Only when accessed by an expert user


### POST

#### POST - activityIdx.php
Stores a new activity index value for a given senior user to the database.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| userID | POST | Yes |
| timeDataCollected | POST | Yes |
| activityIdx | POST | Yes |

##### Return data
* true/false


#### POST - balanceIdx.php
Stores a new balance index value for a given senior user to the database.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| userID | POST | Yes |
| timeDataCollected | POST | Yes |
| balanceIdx | POST | Yes |

##### Return data
* true/false


#### POST - feedbackCustom.php
Stores a new custom feedback message, and (optionally) a link to an exercise, for a given senior user.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| userID | POST | Yes |
| feedbackText | POST | Yes |
| category | POST | Yes |

##### Return data
* true/false


#### POST - mobilityIdx.php
Stores a new mobility index value for a given senior user to the database.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| userID | POST | Yes |
| mobilityIdx | POST | Yes |
| timeDataCollected | POST | Yes |

##### Return data
* true/false


#### POST - seniorUserData.php
Stores a new senior user to the database.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| expertUserID | POST | Yes |
| username | POST | Yes |
| password | POST | Yes |
| firstName | POST | Yes |
| lastName | POST | Yes |
| birthDate | POST | Yes |
| isMale | POST | Yes |
| address | POST | No |
| zipCode | POST | No |
| city | POST | No |
| email | POST | No |
| phone | POST | No |
| weight | POST | No |
| height | POST | No |
| falls3Mths | POST | No |
| falls12Mths | POST | No |
| comment | POST | No |
| usesWalkingAid | POST | No |
| livingIndependently | POST | No |

##### Return data
* true/false


### PUT


#### PUT - activityIdx.php
Overwrites a certain AI value.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| activityIdx | POST | Yes |
| activityIndexID | POST | Yes |

##### Return data
* true/false


#### PUT - balanceIdx.php
Overwrites a certain BI value.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| balanceIdx | POST | Yes |
| balanceIndexID | POST | Yes |

##### Return data
* true/false

#### PUT - feedbackCustom.php
Updates the _showPersonalizedAIFeedback_ or _showPersonalizedBIFeedback_ fields in _SeniorUsers_ for a given senior user.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| seniorUserID | GET | Yes |
| category | GET | Yes |
| value | GET | Yes |

##### Return data
* true/false

#### PUT - feedbackDefault.php
Updates the default feedback messages. Designed to receive all the default feedback messages in one request.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| msg-x[1] | POST | Yes |
| exercise-x[1] | POST | Yes[2] |

[1]: x = feedback message id
[2] Use number smaller than 0 to set no exercise


##### Return data
* true/false


#### PUT - hasAccessedSystem.php
Sets the _hasAccessedSystem_ field in _SeniorUsers_ to 1 when the senior user is question has accessed the system for the first time.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| seniorUserID | GET | Yes |

##### Return data
* true/false


#### PUT - mobilityIdx.php
Overwrites a certain MI value.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| mobilityIdx | POST | Yes |
| mobilityIndexID | POST | Yes |

##### Return data
* true/false

#### PUT - seniorUserActiveStatus.php
Sets the _active_ field in _SeniorUsers_ to 0, making the user not appear in the system any more.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| seniorUserID | GET | Yes |

##### Return data
* true/false

#### PUT - seniorUserData.php
Updates the user data for a given senior user in the database.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| seniorUserID | POST | Yes |
| firstName | POST | Yes |
| lastName | POST | Yes |
| username | POST | Yes |
| address | POST | No |
| zipCode | POST | No |
| city | POST | No |
| email | POST | No |
| phone | POST | No |
| weight | POST | No |
| height | POST | No |
| falls3Mths | POST | No |
| falls12Mths | POST | No |
| comment | POST | No |
| usesWalkingAid | POST | No |
| livingIndependently | POST | No |
##### Return data
* true/false


### DELETE
#### DELETE - feedbackCustom.php
Deletes a certain custom feedback message.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| msgID | GET | Yes |

##### Return data
* true/false