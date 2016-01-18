This is a list of available classes in SkyPy.  Internally, each class is instantiated with a parent Skype instance, and the raw dict from the Skype API call (accessible via the `raw` property).

### SkypeObj

Base object type, inherited by most other types.

### SkypeObjs

Base collection type, used to hold multiple objects of another type.

## Core

### Skype

Fields:
* `user`: property link to the **SkypeUser** of the logged-in account
* `contacts`: property link to the **SkypeContacts** collection
* `chats`: property link to the **SkypeChats** collection

Methods:
* `getEvents()`: retrieve a list of any new events since the last call
* `setPresence([online])`: set the current user's status to Online or Hidden
* `setAvatar(file)`: update the current user's profile picture

### SkypeEventLoop

Inherits from **Skype**.

Additional methods:
* `loop()`: continuously poll for events
* `onEvent(event)`: stub method to act on an event

## Users

### SkypeUser

Fields:
* `id`: Skype username
* `name`: first and last name
* `location`: city, region and country of address
* `avatar`: URL to avatar image
* `mood`: mood message
* `chat`: property link to the relevant 1-to-1 **SkypeChat**

Methods:
* `invite()`: send a contact request to the user

### SkypeContact

Inherits from **SkypeUser**.

Additional fields:
* `language`: two-letter language code
* `phones`: list of phone numbers
* `birthday`: date of birth
* `authorised`: whether the current user has added them as a contact
* `blocked`: whether the current user has blocked them

Additional methods:
* `delete()`: remove the contact from the current user's contact list

### SkypeContacts

Use key lookups to retrieve and cache contact objects as needed.

Methods:
* `contact(id)`: retrieve a specific contact by their username
* `user(id)`: retrieve public information about any user
* `search(query)`: search the Skype Directory for users
* `requests()`: retrieve a list of contact requests

### SkypeRequest

Fields:
* `user`: property link to the related **SkypeUser**
* `greeting`: invite message given by the sender

Methods:
* `accept()`: accept the contact request and add the user to contacts
* `reject()`: decline the contact request

## Conversations

### SkypeChat

Fields:
* `id`: conversation identifier, e.g. `8:<username>` or `19:<thread>@thread.skype`

Methods:
* `getMsgs()`: retrieve a list of any new messages since the last call
* `sendMsg(content[, me][, rich][, edit])`: send a new message, or edit an existing one
* `sendFile(content, name[, image])`: upload a file or photo attachment
* `sendContact(contact)`: share a contact to the conversation
* `delete()`: delete the local conversation and history

### SkypeSingleChat

Inherits from **SkypeChat**.

Additional fields:
* `user`: property link to the related **SkypeUser**

### SkypeGroupChat

Inherits from **SkypeChat**.

Additional fields:
* `topic`: description of the conversation
* `creator`: property link to the related **SkypeUser**
* `users`: list of property links to each **SkypeUser** in the conversation
* `open`: whether the conversation can be joined by URL/blob
* `history`: whether full message history is available to new members
* `picture`: URL to group image
* `joinUrl`: shareable URL to join the chat from a browser

Additional methods:
* `setTopic(topic)`: update or clear the conversation topic message
* `setOpen(open)`: enable or disable public join links
* `setHistory(history)`: enable or disable conversation history
* `addMember(id[, admin])`: add a user to the conversation, or update admin status
* `removeMember(id)`: remove a user from the conversation
* `leave()`: leave the conversation and stop receiving messages

### SkypeChats

Use key lookups to retrieve and cache chat objects as needed.

Methods:
* `chat(id)`: retrieve a specific conversation by its identifier
* `recent()`: retrieve a list of any new conversations since the last call
* `create([members], [admins])`: create a new group conversation

## Messages

### SkypeMsg

Static methods:
* `bold(s)`: apply rich bold formatting to a string
* `italic(s)`: apply rich italic formatting to a string
* `strike(s)`: apply strikethrough formatting to a string
* `mono(s)`: apply monospace formatting to a string
* `link(l[, s])`: create a hyperlink with optional display text
* `emote(s)`: include an emoticon with shortcut expansion

Fields:
* `id`: the message identifier, probably a timestamp
* `type`: raw message type
* `time`: date and time of the message arriving
* `editId`: if an edit, a reference to the original message
* `user`: property link to the related **SkypeUser**
* `chat`: property link to the related **SkypeChat**
* `content`: the body of the message

Methods:
* `plain([entities])`: convert a rich message to plain text
* `edit(content[, me][, rich])`: perform an edit of the message
* `delete()`: remove the message from the conversation

All the following types inherit from **SkypeMsg** unless specified otherwise.

### SkypeContactMsg

Additional fields:
* `contact`: property link to the related **SkypeUser**

### SkypeFileMsg

Additional fields:
* `fileName`: filename of the file
* `fileSize`: size of the file content
* `fileUrlFull`: API link to the file object
* `fileUrlThumb`: API link to the file preview
* `fileUrlView`: web URL to view the file in a browser
* `fileContent`: byte string of the file's content

### SkypeImageMsg

Inherits from **SkypeFileMsg**.

### SkypeCallMsg

Additional fields:
* `state`: current state of the call (started or ended)

### SkypeMemberMsg

Additional fields:
* `member`: user added to or removed from the conversation

### SkypeAddMemberMsg, SkypeRemoveMemberMsg

Both inherit from **SkypeMemberMsg**.

## Events

### SkypeEvent

Fields:
* `id`: unique event identifier, probably starting from `1000`
* `time`: date and time of the event occurring
* `type`: internal event type

All the following types inherit from **SkypeEvent** unless specified otherwise.

### SkypeTypingEvent

Additional fields:
* `user`: property link to the related **SkypeUser**
* `chat`: property link to the related **SkypeChat**
* `active`: whether the user has started or stopped typing

### SkypeMessageEvent

Additional fields:
* `msg`: property link to the related **SkypeMessage**

### SkypeNewMessageEvent, SkypeEditMessageEvent

Both inherit from **SkypeMessageEvent**.

### SkypeCallEvent

Inherits from **SkypeMessageEvent**.

### SkypeChatUpdateEvent

Additional fields:
* `chat`: property link to the related **SkypeChat**
* `horizon`: consumption horizon data

Additional methods:
* `consume()`: mark the conversation as up-to-date

### SkypeChatMemberEvent

Additional fields:
* `users`: list of property links to each **SkypeUser** in the conversation
* `chat`: property link to the related **SkypeChat**

## Inheritance tree

* _object_
  * SkypeObj
    * Skype
      * SkypeEventLoop
    * SkypeConnection
    * SkypeUser
      * SkypeContact
    * SkypeRequest
    * SkypeChat
      * SkypeSingleChat
      * SkypeGroupChat
    * SkypeMsg
      * SkypeContactMsg
      * SkypeFileMsg
        * SkypeImageMsg
      * SkypeCallMsg
      * SkypeMemberMsg
        * SkypeAddMemberMsg
        * SkypeRemoveMemberMsg
    * SkypeEvent
      * SkypePresenceEvent
      * SkypeEndpointEvent
      * SkypeTypingEvent
      * SkypeMessageEvent
        * SkypeNewMessageEvent
        * SkypeEditMessageEvent
      * SkypeCallEvent
      * SkypeChatUpdateEvent
      * SkypeChatMemberEvent
    * SkypeObjs
      * SkypeContacts
      * SkypeChats
* _Exception_
  * SkypeException
    * SkypeApiException
    * SkypeAuthException
