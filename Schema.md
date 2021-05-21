### Users
|id|email|hashedPassword|firstName|primaryLocale|localeIsPublic|avatarId|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|PK/serial|varchar(255)|bstring|varchar(30)|varchar(25) (coords)|boolean|FK: images(id)|
|unique|unique|not unique|not unique|not unique|not unique|unique|
|not null|not null|not null|not null|not null|not null|null|

### Events
|id|ownerId|dateTime|minGroup|maxGroup|location|description|tags|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|PK/serial|FK: users(id)|dateObj|integer|integer|varchar(25) (coords)|text|enum|
|unique|unique|not unique|not unique|not unique|not unique|not unique|not unique|
|all not null-->|||||||null|

### Event Posts
|id|ownerId|eventId|body|
|:-:|:-:|:-:|:-:|
|PK/serial|FK: users(id)|FK: events(id)|text|
|unique|not unique|not unique|not unique|
|not null|not null|not null|not null|

### Attendees
|userId|eventId|
|:-:|:-:|
|FK: users(id)|FK: events(id)|

### Images
|id|url|
|:-:|:-:|
|PK/serial|text|
|unique|unique|
|not null|not null|

### Event Detail Images
|imageId|eventId|
|:-:|:-:|
|FK: images(id)|FK: events(id)|

### Messages
|id|senderId|recipientId|content|
|:-:|:-:|:-:|:-:|
|PK/serial|FK: users(id)|FK: users(id)|text|
|unique|not unique|not unique|not unique|
|not null|not null|not null|not null|

### Notifications
|messageId|userId|
|:-:|:-:|
|FK: messages(id)|FK: users(id)|

![](https://raw.githubusercontent.com/JType33/down-to-friend/master/dtf-schema.png?token=AQWMWRT6MYQ3ORAAOUYZVD3ADGHT6)