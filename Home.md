# Welcome to the ADAPT-AIMS wiki!

## About ADAPT
ADAPT is a research project conducted by SINTEF and NTNU, and its aim is to investigate how ICT can be used to help senior citizens who are in risk of falling. Read more [here](https://www.sintef.no/en/projects/adapt/).

## About AIMS
The AIMS system is a web-based system that uses data collected from a wearable movement sensor (accelerometer, gyroscope and compass), which can say something about the user's risk of falling. The user wears the sensor for a certain period of time, and the sensor data is then collected (this might be done automatically in a future version of the system) and values based on the sensor data are entered into the system. An overview of the system is shown in the image below.

![AIMS overview](http://vavit.no/adapt-staging/wiki-img/overview.png)

## Indexes
The sensor data is used to produce three different indexes, that can tell us something about the physical status of the user.

### Mobility index (MI)
The mobility index (MI) is a representation of the _quality_ of the user's movements. This will hopefully be a good indicator of the user's risk of falling (this is mainly what the researchers at NTNU aims to find out). The rate at which the MI changes can vary greatly from user to user: some might see changes after weeks or even days, while others might not see changes after several months.

UPDATE: As of september 2016, the MI is no longer stored in the system, as it is considered sufficient to present BI and AI values (see sections below) to the senior users.

### Balance index (BI)
The balance index (BI) shows the current balance of the user. This indicator is similar to the mobility index, and unlike the activity index, represents _how_ the user moves, not the quantity of physical activity.

### Activity index (AI)
The activity index (AI) indicates how physically active the user has been (e.g. how many steps the user has taken). This can be used to motivate the user to be more physically active. This index is fairly easy to understand, and the user can see immediate results from after being physically active. However, there is not always a correlation between the amount of physical activity and the user's balance (i.e. risk of falling), so it is important not to focus solely on this index.

## User interfaces
The system presents three different user interfaces, based on whether the user is an administrator, an expert user, or a senior user. All three views are built as a webapp using jQuery Mobile, and will thus work on both mobile devices and computers.

### Senior view

![Senior user view](http://vavit.no/adapt-staging/wiki-img/seniorview.png)

Senior users are presented with a webapp divided into tabs, where the first tab containing charts and an image to represent the current balance index (see image above).

* On the top of the page, a **gauge chart** represents the user's balance index. This chart updates whenever the BI value changes in the database.
* The middle chart presents the changes to the balance index over time.
* The bottom chart presents the changes to the activity index over time.

The second tab presents feedback messages and recommended exercises to the user based on the BI and AI values (these can also be personalized). The third tab presents all exercises registered in the system, along with a log out button. The last tab contains a video presenting the system and how it is used.


### Expert view

#### Main page

![Expert main view](http://vavit.no/adapt-staging/wiki-img/expert-main.png)

When an expert user logs in, the first page presents an overview of all senior users assigned to this expert user, including their age, balance index and activity index. There is also a search field to quickly find a  specific user, and a button to create a new senior user.

#### User detail page


![Expert user detail view](http://vavit.no/adapt-staging/wiki-img/expert-userdetail.png)

The user detail view presents a table with all the information registered about the senior user, a set of buttons, and charts presenting the balance and activity indexes over time.

The buttons lead to the following pages:

* **Register AI/BI**: Contains forms for submitting a new AI and/or BI value. The _from_ and _to_ date pickers are used to select the time period the data for this index was collected over.
* **Write personalized feedback**: A page split into three feedback categories: BI, AI (sitting less), and AI (walking more). For each category there is a table listing all personalized messages created for this category, a form for creating a new message, and a flip switch for turning this kind of personalized feedback on or off. When turned on, the senior user will be shown this message instead of the default one.
* **Feedback log**: A log of all feedback messages (default and personalized) for all three categories (as mentioned above) that has been displayed to the senior user.
* **Send SMS**: A form for sending an SMS message to the senior user.
* **Edit user data**: A form with fields for each of the editable attributes of the senior user.
* **Delete user**: Opens a dialog, asking the user to confirm the action. A senior user and the associated data is not deleted from the database, but is marked as inactive, and will not be displayed to any expert user. Can be restored by accessing the database directly.

### Admin view
In the administrator view, there is a form for creating new expert users, and when selecting an expert user, one can select the senior user that this expert has access to.

## Exercises

At the time of writing (2016.07.17), the ability to edit and add new exercises through the expert view of the system has not been implemented. In order to edit or add new exercises, one must access the database used by the system.

Exercises are organized in exercise groups. Each exercise group has three exercises. These three exercisee are variations of the same exercise, adapted to either low, medium or high BI level. An exercise group and its 'child' exercises can either be balance exercises or strength exercises.

The database tables relating to exercises are _ExerciseGroups_ and _Exercises_. The field _exerciseType_ in _ExerciseGroups_ table specifies if the group holds balance exercises (0) or strength exercises (1).

In the _Exercises_ table, the field _exerciseGroupID_ needs to be set equal to the field with the same name of the parent group in the _exerciseGroups_ table.

_indexSection_ specifies whether the exercise is tailored to users with low (-1), medium (0) or high (1) BI.

_textList_ contains text displayed in a bulleted list. A semicolon (;) indicates a new bullet point. _textPreList_ and _textPostList_ is text displayed before and after the bulleted list, respectively. _textPostListBold_ is displayed after _textPostList_, and is styled in bold. Note that any of these fields can be left blank by setting their value to NULL.

The field _imgFilename_ is a reference to the filename of the image that is to be displayed along with the exercise description. Exercise images are stored on the web server in the directory _senior/img/exercises/_.

## Database structure

![ER diagram](http://vavit.no/adapt-staging/wiki-img/er.png)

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
| showPersonalizedBIFeedback | bit(1) | No | | |
| showPersonalizedAISittingFeedback | bit(1) | No | | |
| showPersonalizedAIWalkingFeedback | bit(1) | No | | |
| comment | varbinary(1000) | Yes | | |
| hasAccessedSystem | bit(1) | No | | |
| AIChartLineValue | double(4,3) | No | | |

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

### _Settings_ table
| Name | Type | Null | PK | FK |
| --- | --- | --- | --- | --- |
| BIThresholdLower | double(4,3) | No | | |
| BIThresholdUpper | double(4,3) | No | | |
| maxXAxisIntervalDays | int(11) | No | | |
| BIImgHeader | varchar(50) | No | | |
| BIChartHeader  | varchar(50) | No | | |
| AIChartHeader | varchar(50) | No | | |
| BIImgLabelLow | varchar(50) | No | | |
| BIImgLabelHigh | varchar(50) | No | | |
| BIChartSpectrumLabelLow | varchar(50) | No | | |
| BIChartSpectrumLabelMedium | varchar(50) | No | | |
| BIChartSpectrumLabelHigh | varchar(50) | No | | |
| BIChartLineText | varchar(50) | No | | |
| AIChartLineText | varchar(50) | No | | |
| BIImgHelpTooltipText | varchar(1000) | No | | |
| BIChartHelpTooltipText | varchar(1000) | No | | |
| AIChartHelpTooltipText | varchar(1000) | No | | |

Another separate table containing settings for BI threshold and general chart settings, as well as text strings displayed in the senior view.


### _ExpertSeniorLink_ table
| Name | Type | Null | PK | FK |
| --- | --- | --- | --- | --- |
| expertUserID | int(11) | No | * | ExpertUsers.userID |
| seniorUserID | int(11) | No | * | SeniorUsers.userID |

This table links expert users to senior users. An expert user does not nessecarily have access to every senior user - the senior users could be split into groups and assigned to different expert users. Thus, only senior users that are linked in this table are displayed for a certain expert user.

### _BalanceIndexes_ table
| Name | Type | Null | PK | FK |
| --- | --- | --- | --- | --- |
| balanceIndexID | int(11) | No | * | |
| userID | int(11) | No | | SeniorUsers.userID |
| timeUpdated | datetime | No | | |
| dateFrom | date | No | | |
| dateTo | date | No | | |
| value | double(4,3) | No | | |

All registered balance indexes are stored here. The _dateFrom_ and _dateTo_ fields stores the period of time the sensor was collecting data to calculate this index. timeUpdated_ means when the value is stored in the database and available for the senior user to see.

### _ActivityIndexes_ table
| Name | Type | Null | PK | FK |
| --- | --- | --- | --- | --- |
| activityIndexID | int(11) | No | * | |
| userID | int(11) | No | | SeniorUsers.userID |
| timeUpdated | datetime | No | | |
| dateFrom | date | No | | |
| dateTo | date | No | | |
| value | mediumint(9) | No | | |

Very similar to the _BalanceIndexes_ table, but stores activity indexes.

### _FeedbackMsgDefault_ table
| Name | Type | Null | PK | FK |
| --- | --- | --- | --- | --- |
| msgID | int(11) | No | * | |
| feedbackText | varbinary(1000) | No | | |
| timeCreated | datetime | No | | |
| category | int(1) | No | | |
| AIFeedbackType | tinyint(1) | No | | |
| idx | int(1) | No | | |
| balanceExerciseID | int(11) | Yes | | Exercises.exerciseID |
| strengthExerciseID | int(11) | Yes | | Exercises.exerciseID |

Stores default feedback messages that is displayed to senior users based on their current AI and BI value. The _category_ field says whether the message is connected to the user's physical activity (category=0) or balance (category=1), the _AIFeedbackType_ field indicates whether the AI feedback is about sitting less (0) or walking more (1), and the _idx_ field corresponds to the AI/BI value.

### _FeedbackMsgCustom_ table
| Name | Type | Null | PK | FK |
| --- | --- | --- | --- | --- |
| msgID | int(11) | No | * | |
| userID | int(11) | No | | SeniorUsers.userID |
| feedbackText | varbinary(1000) | No | | |
| timeCreated | datetime | No | | |
| category | int(1) | No | | |
| AIFeedbackType | tinyint(1) | No | | |
| balanceExerciseID | int(11) | Yes | | Exercises.exerciseID |
| strengthExerciseID | int(11) | Yes | | Exercises.exerciseID |
| internalComment | varbinary(1000) | Yes | | |

Similar to _FeedbackMsgDefault_, but stores personalized feedback messages (i.e. not default messages displayed based on sensor data) created for a certain senior user. The _category_ field says whether the message is connected to the user's physical activity (category=0) or balance (category=1), and the _AIFeedbackType_ field indicates whether the AI feedback is about sitting less (0) or walking more (1).

### _FeedbackMsgCustomLog_ table
| Name | Type | Null | PK | FK |
| --- | --- | --- | --- | --- |
| msgID | int(11) | No | * | FeedbackMsgCustom.msgID |
| timeStart | datetime | No | * | |
| timeEnd | datetime | Yes | * | |

This table is written every time custom feedback is turned on, or a new custom feedback message is stored while this type of custom feedback is turned on for the selected senior user. The purpose of this is to be able to generate a log of when default messages and custom messages has been displayed to the senior user.

### _ExerciseGroups_ table
| Name | Type | Null | PK | FK |
| --- | --- | --- | --- | --- |
| exerciseGroupID | int(11) | No | * | |
| exerciseGroupName | varchar(500) | No | | |
| exerciseType | tinyint(1) | No | | |

Stores a group of similar exercises. Each exercise group contains three exercise variations stored in the _Exercises_ table, divided based on the BI value.

### _Exercises_ table
| Name | Type | Null | PK | FK |
| --- | --- | --- | --- | --- |
| exerciseID | int(11) | No | * | |
| indexSection | tinyint(1) | No | | |
| title | varchar(50) | No | | |
| imgFilename | varchar(50) | Yes | | |
| textPreList | varchar(500) | Yes | | |
| textList | varchar(1000) | Yes | | |
| textPostList | varchar(200) | Yes | | |
| textPostListBold | varchar(200) | Yes | | |
| exerciseGroupID | int(11) | No | | ExerciseGroups.exerciseGroupID |

Stores data about exercises that can be suggested and presented to a senior user. These exercises can be linked to both personalized and default BI feedback messages.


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
| GET | allExpertData.php |
| GET | allSeniorData.php |
| GET | balanceIdx.php |
| POST | balanceIdx.php |
| PUT | balanceIdx.php |
| GET | checkUsernameAvailability.php |
| GET | exerciseGroups.php |
| GET | exercises.php |
| GET | expertUsers.php |
| POST | expertUsers.php |
| GET | feedback.php |
| GET | feedbackCustom.php |
| POST | feedbackCustom.php |
| PUT | feedbackCustom.php |
| DELETE | feedbackCustom.php |
| GET | feedbackDefault.php |
| POST | feedbackDefault.php |
| PUT | hasAccessedSystem.php |
| GET | newestChangeTime.php |
| POST | sendSMS.php |
| PUT | seniorUserActiveStatus.php |
| GET | seniorUserData.php |
| POST | seniorUserData.php |
| PUT | seniorUserData.php |
| GET | seniorUserOverview.php |
| GET | settings.php |
| PUT | settings.php |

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

#### GET - allExpertData.php
Gets all relevant information about a given expert user.

##### Request parameters
None.

##### Return data
Array of arrays:
* seniorUsers
* feedbackDefault
* feedbackDefaultAll
* exerciseGroups
* settings
* feedbackCustomLog

#### GET - allSeniorData.php
Gets all relevant information about a given senior user.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| seniorUserID | GET | Yes |

##### Return data
Array:
* seniorUserDetails
* settings
* newestChangeTime
* activityIndexes
* balanceIndexes
* feedback
* exerciseGroups
* newestAI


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


#### GET - checkUsernameAvailability.php.php
Checks the database whether the submitted username is already taken.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| username | GET | Yes |

##### Return data
* userID (-1 means username is available)


#### GET - exerciseGroups.php
Fetches all exerciseGroups and exercises belonging to each group.

##### Request parameters
None.

##### Return data
Array:
* exerciseGroupID
* exerciseGroupName
* exerciseType
* exercises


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


#### GET - expertUsers.php
Returns all expert users and the ID's of their connected senior users

##### Request parameters
None.

##### Return data
* userID
* username
* firstName
* lastName
* Array: seniorUsers


#### GET - feedback.php
Returns the current AI and BI personalized feedback and, if current BI and AI values are set as parameters, current default feedback is also returned.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| seniorUserID | GET | Yes |
| category | GET | Yes |
| idx | GET | Yes |

##### Return data
Array:
* custom
* msgID
* feedbackText
* timeCreated
* category
* AIFeedbackType
* balanceExerciseID
* strengthExerciseID


#### GET - feedbackCustom.php
Gets all personalized feedback messages and linked exercises (if any) for a given senior user.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| seniorUserID | GET | Yes |

##### Return data
Array:
* msgID
* userID
* feedbackText
* timeCreated
* category
* AIFeedbackType
* balanceExerciseID
* strengthExerciseID
* internalComment


#### GET - feedbackDefault.php
Gets all default feedback messages and linked exercises (if any), or a specific default messages if parameters are sent.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| getAll (if not set, all the others except _AIFeedbackType_ are required) | GET | No |
| category | GET | No |
| idx | GET | No |
| AIFeedbackType | GET | No |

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


#### GET - newestChangeTime.php
Gets the most recent time when either the ActivityIndexes, BalanceIndexes or FeedbackMsgCustom tables were edited.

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
* showPersonalizedBIFeedback
* showPersonalizedAISittingFeedback
* showPersonalizedAIWalkingFeedback
* comment
* hasAccessedSystem
* AIChartLineValue


#### GET - seniorUserOverview.php
Gets basic information about the senior users that a given expert user has access to. If accessed by the admin user, all senior users are returned.

##### Request parameters
None (userID of expert user is extracted from the token).

##### Return data
* Users.userID
* Users.firstName
* Users.lastName
* SeniorUsers.birthDate


#### GET - settings.php
Returns general settings for the system stored in the database.

##### Request parameters
None.

##### Return data
* BIThresholdLower
* BIThresholdUpper
* maxXAxisIntervalDays
* BIImgHeader
* BIChartHeader
* AIChartHeader
* BIImgLabelLow
* BIImgLabelHigh
* BIChartSpectrumLabelLow
* BIChartSpectrumLabelMedium
* BIChartSpectrumLabelHigh
* BIChartLineText
* AIChartLineText
* BIImgHelpTooltipText
* BIChartHelpTooltipText
* AIChartHelpTooltipText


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


#### POST - expertUsers.php
Stores a new expert user to the database

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| username | POST | Yes |
| password | POST | Yes |
| firstName | POST | Yes |
| lastName | POST | Yes |

##### Return data
* userID


#### POST - feedbackCustom.php
Stores a new custom feedback message for a given senior user.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| userID | POST | Yes |
| feedbackText | POST | Yes |
| category | POST | Yes |
| customFeedbackOn | POST | Yes |
| AIFeedbackType | POST | No |
| comment | POST | No |

##### Return data
* true/false


#### POST - feedbackDefault.php
Writes one or more new default feedback messages. Designed to receive all the default feedback messages in one request.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| msg-x[1] | POST | Yes |
| balanceExercise-x[1] | POST | Yes[2] |
| strengthExercise-x[1] | POST | Yes[2] |

[1]: x = feedback message id
[2] Use number smaller than 0 to set no exercise


##### Return data
Array:
* oldRecord
* newRecord


#### POST - sendSMS.php
Sends an SMS message to one or more recipients through KeySMS.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| msg | POST | Yes |
| phone[] | POST | Yes |

##### Return data
* response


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
| AIChartLineValue | POST | No |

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
Updates the _showPersonalizedBIFeedback_, _showPersonalizedAISittingFeedback_, or _showPersonalizedAIWalkingFeedback_ fields in the _SeniorUsers_ table for a given senior user.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| seniorUserID | GET | Yes |
| category | GET | Yes |
| value | GET | Yes |
| AIFeedbackType | GET | No |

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
| AIChartLineValue | POST | No |

##### Return data
* true/false


#### PUT - settings.php
Updates the general settings and text strings used in the system.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| BIThresholdLower | POST | Yes |
| BIThresholdUpper | POST | Yes |
| maxXAxisIntervalDays | POST | Yes |
| BIImgHeader | POST | Yes |
| BIChartHeader | POST | Yes |
| AIChartHeader | POST | Yes |
| BIImgLabelLow | POST | Yes |
| BIImgLabelHigh | POST | Yes |
| BIChartSpectrumLabelLow | POST | Yes |
| BIChartSpectrumLabelMedium | POST | Yes |
| BIChartSpectrumLabelHigh | POST | Yes |
| BIChartLineText | POST | Yes |
| AIChartLineText | POST | Yes |
| BIImgHelpTooltipText | POST | Yes |
| BIChartHelpTooltipText | POST | Yes |
| AIChartHelpTooltipText | POST | Yes |

##### Return data
Same as for GET-request to settings.php


### DELETE
#### DELETE - feedbackCustom.php
Deletes a certain custom feedback message. Currently not used in the system.

##### Request parameters
| Name | Parameter type | Required |
| --- | --- | --- |
| msgID | GET | Yes |

##### Return data
* true/false