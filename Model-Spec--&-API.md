# API Specification 
* All values are strings unless otherwise specified with parentheses
* All parameters must be specified unless designated with `?` to indicate optionality or assigned to a default value
* Returned fields can potentially be null if designated with `?` to indicate optionality
* All POST requests require parameters to be sent in body, while GET requests require parameters to be sent in the URL in the following format: `?parameter1=value1&p2=v2`
* Fields will be returned via a callback function
## UserDB
### createUser (POST)
* Description: Create a user account based on parameters. Will return `id` (userID) if `success` and `error` otherwise.
* Parameters: `countryCode, phoneNumber, email, password, firstName, lastName, interests ([string] of tags)`
  * Note: `phone` (combination of `countryCode` and `phoneNumber`) and `email` must both be unique
* Returns: `success (boolean), id? (ObjectId of User), error?`
### loginUserWithPhone (POST)
* Description: Checks if a user with the specified phone and password exists.
* Parameters: `countryCode, phoneNumber, password`
* Returns: `success (boolean), id? (ObjectId of User), error?`
### loginUserWithEmail (POST)
* Description: Checks if a user with the specified email and password exists.
* Parameters: `email, password`
* Returns: `success (boolean), id? (ObjectId of User), error?`
### modifyUser (PUT)
* Description: Modifies a user account info based on parameters. 
* Parameters: `id (ObjectId of User), fieldToChange (int), newValue (of the corresponding type)`, `oldPassword?`
  * Note: Possible meanings of `fieldToChange`: `0=phone, 1=email, 2=password, 3=firstName, 4=lastName, 5=interests`
  * Note: if changing `phone` or `email`, fail if the `newValue` is already associated with some User
  * Note: `newValue` is an object of `{countryCode, phoneNumber}` if `fieldToChange=0`
  * Note: the `oldPassword` field is only non-null if `fieldToChange=2`
* Returns: `success (boolean), error?`
### getUserDetails (GET)
* Description: Gets most of the user’s information to be displayed on the profile page or the settings page. 
* Parameters: `id (ObjectId of User)`
* Returns: `success (boolean), user?: {phone, email, firstName, lastName, [interests], [posts: {id, itemName, itemNumTarget, itemNumCurrent, pricePerItem, ownerName, status, [tags]}], [wishList: {id, itemName, itemNumTarget, itemCurrent, pricePerItem, ownerName, status, [tags]}]}, error?`
### getChats (GET)
* Description: Gets all the chats the given user is in 
* Parameters: `id (ObjectId of User)`
* Returns: `success (boolean), chats: [{chatId (ObjectId of Chat), chatName, hasUpdates (bool)}], error?`

## PostDB
### addPost (POST)
* Description: Create a post based on parameters. Will return `id (postID)` if `success` and `error` otherwise.
* Parameters: `itemName, itemNumTarget (int), itemNumCurrent (int), pricePerItem (float), itemURL, itemDescription, ownerId (ObjectId of User), tags ([string] of tags)`
* Returns: `success (boolean), id? (ObjectId of Post), error?`
### addComment (POST)
* Description: Add a comment to a specific post 
* Parameters: `authorId (ObjectId of User), postId (ObjectId of Post), content`
* Returns: `success (boolean), error?`
### getPost (GET)
* Description: Get the details, group info, and comments for a specific post. 
* Parameters: `id (ObjectId of Post)`
* Returns: `success (boolean), post: {itemName, itemNumTarget (int), itemNumCurrent (int), pricePerItem (float), itemURL, itemDescription, owner: {firstName, lastName, phone: {countryCode, phonNumber}, email}, group: [{firstName, lastName, quantity}], comments: [{content, author: {id, name}, createdAt}]?, createdAt, status (int), [tags]}, error?`
### getAllPosts (GET) (INTERNAL)
* Description: Get all posts sorted in inverse order of creation time.
* Parameters: (none)
* Returns: `success (boolean), [{id (ObjectId of Post), itemName, pricePerItem (float), createdAt, [tags]}], error?`
### getSortedPostsInRange (GET)
* Description: Get a subsection of posts sorted in inverse order of creation time to be displayed on the home page.
* Parameters: `startIdx (int, inclusive), endIdx (int, exclusive)`
* Returns: `success (boolean), [{id (ObjectId of Post), itemName, pricePerItem (float), createdAt, [tags]}], error?`
### getSortedPostsByTags (GET)
* Description: Get a subsection of posts matching the given tags sorted in inverse order of creation time to be displayed on the home page.
* Parameters: `startIdx (int, inclusive), endIdx (int, exclusive), [tags]`
* Returns: `success (boolean), [{id (ObjectId of Post), itemName, pricePerItem (float), createdAt, [tags]}], error?`
### getSortedPostsByKeyword (GET)
* Description: Get a subsection of posts matching the given keyword sorted in inverse order of creation time to be displayed on the home page.
* Parameters: `startIdx (int, inclusive), endIdx (int, exclusive), keyword`
* Returns: `success (boolean), [{id (ObjectId of Post), itemName, pricePerItem (float), createdAt, [tags]}], error?`
### joinGroup(POST)
* Description: Add a user to a group associated with a post. Do nothing if the user is already in the group.
* Parameters: `userId (ObjectId of User), postId (ObjectId of Post), quantity (int)`
* Returns: `success (boolean), error?`
### leaveGroup(POST)
* Description: Delete a user from a group associated with a post. Do nothing if the user is not in the group.
* Parameters: `userId (ObjectId of User), postId (ObjectId of Post)`
* Returns: `success (boolean), error?`
### changePostStatus (POST)
* Description: Change the status of a post (only the owner can perform this operation)
* Parameters: `userId` (ObjectId of User who initiated action/currently logged in), `postId` (ObjectId of Post), `newStatus` (int)
  * Note: possible meanings of `newStatus`: `0` = open and target unreached, `1` = open and target reached, `2` = locked, `3` = closed
* Returns: `success (boolean), error?`
## NotificationDB
### createNotification (POST)
* Description: Creates a new notification 
* Parameters: `userIds: [userId] (ObjectId of Users to notify), content`
* Returns: `success (boolean), id? (ObjectId of Notification), error?`
### getNotificationsForUser (GET) (INTERNAL)
* Description: Gets all notifications for an user sorted in reverse order by creation time
* Parameters: `userId (ObjectId of User)`
* Returns: `success (boolean), notifications: [{content, createdAt}], error?`
### getNotificationsForUserInRange (GET)
* Description: Gets the subset of notifications for an user in the range of startIdx-th (inclusive) to endIdx-th (exclusive) in the array of notifications sorted in reverse order by creation time; if the total number of notifications is smaller than the length of the range, all posts are returned. Used for display in the notification component
* Parameters: `userId (ObjectId of User), startIdx (int), endIdx (int)`
* Returns: `success (boolean), notifications: [{content, createdAt}], error?`
## ChatDB
### createChat (POST)
* Description: Create a chat based on parameters. Will return `id` (ObjectId of Chat) if `success` and `error` otherwise.
* Parameters: `postId (ObjectId of Post), members: [userId]? (ObjectId of User)`
* Returns: `success (boolean), id? (ObjectId of Chat), error?`
### joinChat (POST)
* Description: Add the specified user to the specified chat; do nothing if the user is already in the chat.
* Parameters: `userId` (ObjectId of User), `chatId` (ObjectId of Chat)
* Returns: `success (boolean), error?`
### leaveChat (POST)
* Description: Remove the specified user from the specified chat; do nothing if the user is not in the chat.
* Parameters: `userId` (ObjectId of User), `chatId` (ObjectId of Chat)
* Returns: `success (boolean), error?`
### getChatMessages (GET) (INTERNAL)
* Description: Gets all chat messages in a given chat sorted in chronological order by creation time
* Parameters: `chatId (ObjectId of Chat)`
* Returns: `success (boolean), messages: [{author, content, createdAt}], error?`
### getChatMessagesInRange (GET)
* Description: Gets chat messages in a given chat in the range specified by `startIdx` (inclusive) and `endIdx` (exclusive) in reverse order by creation time but returned in forward order of creation time. For instance, if `startIdx` is 0 and `endIdx` is 20, gets the 20 newest messages in chronological order. If the total number of chat messages is smaller than the length of the range, return all chat messages in chronological order.
* Parameters: `chatId (ObjectId of Chat), startIdx (int), endIdx (int)`
* Returns: `success (boolean), messages: [{author, content, createdAt}], error?`
### getChatMessagesAfterTime (GET)
* Description: Gets all chat messages in a given chat after a given timestamp. Returns the messages in an array sorted in chronological order.
* Parameters: `chatId (ObjectId of Chat), timestamp`
* Returns: `success (boolean), messages: [{author, content, createdAt}], error?`
### createMessage (POST)
* Description: Creates a message sent by a given user in a given chat with the given content. Returns the id of the message if success and error otherwise.
* Parameters: `userId` (ObjectId of User), `chatId` (objectID of Chat), `content`
* Returns: `success (boolean), id? (ObjectId of Message), error?`

# Model Specification
* Schema: [] = array
## User 
* `_id (ObjectId)`
* `phone ({countryCode, phoneNumber})`
* `email (string)`
* `password (string, hashed)`
* `firstName (string)`
* `lastName (string)`
* `interests ([string] of tags)`
* `createdAt (string)`
* `wishList ([ObjectId] of Posts)`
* `posts ([ObjectId] of Posts)` (posts owned by the user or the user is involved in)
* `chats ([ObjectId] of Chats)`
* lastCheckNotificationTimestamp (string)
  * Updated when the user makes an action (mouseclick, scrolling) inside the notifications component
* `friends ([ObjectId] of Users)` (if implement friendship)
* `reputation (float)` (if implement reputation system)

## Post
* `_id (ObjectId)`
* `itemName (string)`
* `itemNumTarget (int)`
* `itemNumCurrent (int)`
* `pricePerItem (float)`
* `itemURL (string)`
* `itemDescription (string)`
* `ownerID (ObjectId of User)`
* `group ([{userId (ObjectId of User), quantity (int)}])`
* `comments ([{content (string), author (ObjectId of User), authorName (string), createdAt (string)}])`
* `createdAt (string)`
* `status` (int, `0` = open and target unreached, `1` = open and target reached, `2` = locked, `3` = closed)
  * Locked = no change in members allowed
    * Meant to imply purchase/arrangement is in progress 
  * Closed = fulfilled and archived
* `tags ([string])`

## Tag
* `_id (ObjectId)`
* `name (string)`
* `users ([ObjectId] of interested users)`
* `posts ([ObjectId] of posts)`

## Notification
* `_id (ObjectId)`
* `content (string)`
* `createdAt (string)`

## Chat
* `_id (ObjectId)`
* `members: [{userId (ObjectId of User), lastActiveTimestamp (string)}]`

## Message
* `_id (ObjectId)`
* `chatID (ObjectId)`
* `createdAt (string)`
* `sender (ObjectId of User)`
* `content (string)`