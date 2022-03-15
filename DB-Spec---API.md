# API Specification 
* All values are strings unless otherwise specified with parentheses
* All parameters must be specified unless designated with `?` to indicate optionality or assigned to a default value
* Returned fields can potentially be null if designated with `?` to indicate optionality
* All POST requests require parameters to be sent in body, while GET requests require parameters to be sent in the URL in the following format: `?parameter1=value1&p2=v2`
* Fields will be returned via a callback function
## UserDB
### createUser (POST)
* Description: Create a user account based on parameters. Will return `id (userID)` if `success` and `error` otherwise.
* Parameters: `phone ({countryCode, phoneNumber}), email, password, firstName, lastName, interests ([string] of tags)`
  * Note: `phone` and `email` must both be unique
* Returns: `success (boolean), id? (ObjectId of User), error?`
### loginUserWithPhone (POST)
* Description: Checks if a user with the specified phone and password exists.
* Parameters: `phone, password`
* Returns: `success (boolean), id? (ObjectId of User), error?`
### loginUserWithEmail (POST)
* Description: Checks if a user with the specified email and password exists.
* Parameters: `email, password`
* Returns: `success (boolean), id? (ObjectId of User), error?`
### modifyUser (POST)
* Description: Modifies a user account info based on parameters. 
* Parameters: `id (ObjectId of User), fieldToChange (int), newValue (of the corresponding type)`
  * Note: Possible meanings of `fieldToChange`: `0=phone, 1=email, 2=password, 3=firstName, 4=lastName, 5=interests`
  * Note: if changing `phone` or `email`, fail if the `newValue` is already associated with some User
* Returns: `success (boolean), error?`
### getUserDetails (GET)
* Description: Gets most of the user’s information to be displayed on the profile page or the settings page. 
* Parameters: `id (ObjectId of User)`
* Returns: `success (boolean), user?: {phone, email, firstName, lastName, [interests], [wishList]}, error?`

## PostDB
### addPost (POST)
* Description: Create a post based on parameters. Will return `id (postID)` if `success` and `error` otherwise.
* Parameters: `itemName, itemNumTarget (int), itemNumCurrent (int), pricePerItem (float), itemURL, itemDescription, tags ([string] of tags)`
* Returns: `success (boolean), id? (ObjectId of Post), error?`
### addComment (POST)
* Description: Add a comment to a specific post 
* Parameters: `authorId (ObjectId of User), postId (ObjectId of Post), content`
* Returns: `success (boolean), error?`
### getPost (GET)
* Description: Get the details, group info, and comments for a specific post. 
* Parameters: `id (ObjectId of Post)`
* Returns: `success (boolean), itemName, itemNumTarget (int), itemNumCurrent (int), pricePerItem (float), itemURL, itemDescription, owner: {firstName, lastName, phone, email}, group: [{firstName, lastName, quantity}], comments: [{content, author: {firstName, lastname}, createdAt}]?, createdAt, status (int), [tags], error?`
### getAllPosts (GET)
* Description: Get all posts sorted in inverse order of creation time for the home page.
* Parameters: (none)
* Returns: `success (boolean), [{id (ObjectId of Post), itemName, pricePerItem (float), createdAt, [tags]}], error?`
### joinGroup(POST)
* Description: Add a user to a group associated with a post.
* Parameters: `userId (ObjectId of User), postId (ObjectId of Post), quantity (int)`
* Returns: `success (boolean), error?`
### leaveGroup(POST)
* Description: Delete a user from a group associated with a post.
* Parameters: `userId (ObjectId of User), postId (ObjectId of Post)`
* Returns: `success (boolean), error?`

# DB Specification
* Schema: [] = array
## User 
* `_id (ObjectId)`
* `phone ({countryCode, phoneNumber})`
* `email (string)`
* `password (string, hashed)`
* `firstName (string)`
* `lastName (string)`
* `interests ([string] of tags)`
* `wishList ([ObjectId] of Posts)`
* `chats ([ObjectId] of Chats)`
* `lastActionTimestamp (string)`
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
* `comments ([{content (string), author (ObjectId of User), createdAt (string)}])`
* `createdAt (string)`
* `status (int, 0 = open, 1 = full, 2 = locked)`
  * Open = new members can join
  * Full = no new members can join, existing members can leave
  * Locked = no change in members allowed
    * Meant to imply purchase/arrangement is in progress 
* `tags ([string])`

## Tag
* `_id (ObjectId)`
* `name (string)`
* `users ([ObjectId] of interested users)`
* `posts ([ObjectId] of posts)`

## Notification
* `_id (ObjectId)`
* `content (string)`
* `user (ObjectId of User)`
* `isSeen (bool)`
* `createdAt (string)`

## Chat
* `_id (ObjectId)`
* `members ([ObjectId] of Users)`

## Message
* `_id (ObjectId)`
* `chatID (ObjectId)`
* `createdAt (string)`
* `sender (ObjectId of User)`
* `content (string)`