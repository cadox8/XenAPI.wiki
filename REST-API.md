This wiki is outdated and does not contain every feature (as they’re not documented), feel free to open an issue if you have any questions.

## <a name="toc" href="#toc">Table of Contents</a>
* <a href="#actions">Sumary of Actions</a>
* <a href="#error">Error Codes</a>
* <a href="#uerror">User Error Codes</a>
* <a href="#ap">Aditional Parameters</a>

Here’s a complete list of all the different actions and their response.

For these examples I’m using these the following values:

| Username | Cadox8 |
| --- | --- |
| User Hash | JDJhJDEwJEd4U2xRQUNNTVJnTzFOM282anZYd08wRk1DTC52NFJtYWtDVHZaNHo1SUZvR0hzUVpLTkU2 |
| API Key | e65ef8da-ca6a-437c-ab8b-4b2e9e86cd10 |


## <a name="actions" href="#actions">Summary of actions</a>
* <a href="#authenticate">Authenticate</a>
* <a href="#editUser">Edit User</a>
* <a href="#getAddon">Get Addon</a>
* <a href="#getAddons">Get Addons</a>
* <a href="#getActions">Get Actions</a>
* <a href="#getAlerts">Get Alerts</a>
* <a href="#getAvatar">Get Avatar</a>

-----

### <a name="authenticate" href="#authenticate">Authenticate</a>
Authenticates the user and returns the hash that the user has to use for future requests.


| Action | Version | Supported |
| :-: | :-: | :-: |
| authenticate | 1.0 | <a href="#per">performance</a> |

#### Error Codes
| ErrorID | Cause of Error |
| :-: | :-: |
| 1 | The “username” parameter was set but empty |
| 1 | The “password” parameter was set but empty |
| 3 | The “username” parameter was not set |
| 3 | The passsword parameter was not set |
| 4 | The “username” parameter is not a registered user |
| 5 | Wrong username or password |

#### Request
```php
api.php?action=authenticate&username=USERNAME&password=PASSWORD
```
#### Example
```php
api.php?action=authenticate&username=cadox8&password=password
```

#### Reply
```json
{
  "hash": "JDJhJDEwJEd4U2xRQUNNTVJnTzFOM282anZYd08wRk1DTC52NFJtYWtDVHZaNHo1SUZvR0hzUVpLTkU2"
}
```

-----

### <a name="editUser" href="#editUser">Edit User</a>
Edit the specified user.

| Action | Version | Supported |
| :-: | :-: | :-: |
| editUser | 1.4 | <a href="#per">performance</a> |

**NOTES**
>Make sure this request is sent over a secure connection as you don’t want a MIM attack of the password (password is sent in plain text).

>This action also only works with an API key, any attempt on using this action without an API key will result in error id #10 being thrown.

>If no values are changed, user error id #3 will be thrown.

>The return response will depend on the values changed of the user.


#### Error Codes
| ErrorID | Cause of Error |
| :-: | :-: |
| 1 | The “user” parameter was set but empty |
| 1 | The “user” parameter was set but empty |
| 3 | The “user” parameter was not set |
| 7 | The user edit failed |
| 10 | API key was not used |

#### Required Parameters
| Parameter Value | Description | Example |
| :-: | :-: | :-: |
| user | The user to edit | cadox8 |

#### Additional Parameters
| Parameter Value | Description | Example |
| :-: | :-: | :-: |
| username | The new username | cadox |
| password | The new password | pa55word |
| email | The new email | cadox8@gmail.com |
| group | The new group | Administrator |
| gender | The new gender | male |
| custom_title | A new custom title | Developer |
| style_id | The new user style | 3 |
| timezone | The new timezone | Europe\Madrid |
| visible | If user is visible or not | 1 |
| dob_day | The date of birth day | 23 |
| dob_month | The date of birth month | 04 |
| dob_year | The date of birth year | 1999 |
| user_state | The user state | valid |
| custom_fields | The custom field(s) and value | field_1=value_1,field_2=value_2 |
| add_groups | Add the user to secondary group(s) | 5,6,9 |
| remove_groups | Remove user from group(s) | 5,9 |
| trophy_points | Amount of trophy points. | 7 |

#### Request
```php
api.php?action=editUser&user=USERNAME&FIELD=EDIT_VALUE&hash=API_KEY
```
#### Example
```php
api.php?action=editUser&user=cadox8&username=NewUsername&hash=e65ef8da-ca6a-437c-ab8b-4b2e9e86cd10
```
#### Reply
```json
{
  "username":"NewUsername"
}
```

-----

### <a name="getAddon" href="#getAddon">Get Addon</a>
Returns any relevant addon information about the specified by the **“value”** parameter.

| Action | Version | Supported |
| :-: | :-: | :-: |
| getAddon | 1.2 | <a href="#per">performance</a> |

#### Error Codes
| ErrorID | Cause of Error |
| :-: | :-: |
| 1 | The “value” parameter was set but empty |
| 3 | Neither of the “value” and “hash” parameters were set |
| 4 | The “value” parameter is not installed |

#### Requests
```php
api.php?action=getAddon&value=ADDON_ID&hash=USERNAME:HASH
```
```php
api.php?action=getAddon&value=ADDON_ID&hash=API_KEY
```
#### Examples
```php
api.php?action=getAddon&value=PostRating&hash=cadox8:JDJhJDEwJEd4U2xRQUNNTVJnTzFOM282anZYd08wRk1DTC52NFJtYWtDVHZaNHo1SUZvR0hzUVpLTkU2
```
```php
api.php?action=getAddon&value=PostRating&hash=e65ef8da-ca6a-437c-ab8b-4b2e9e86cd10
```
#### Reply
```json
{
  "id": "PostRating",
  "title": "Post Ratings",
  "version": "1.5.0",
  "enabled": true,
  "url": "http:\/\/xenforo.com\/community\/resources\/post-ratings-taking-likes-to-the-next-level.410\/"
}
```

-----

### <a name="getAddons" href="#getAddons">Get Addons</a>
Returns all the installed addons, if type is not specified, default (all) is used instead.

| Action | Version | Supported |
| :-: | :-: | :-: |
| getAddons | 1.2 | <a href="#per">performance</a> |

#### Aditional Parameters
| Parameter value | Description |
| :-: | :-: |
| all | This is default, and will return all the addons, ignoring if they are installed or not. |
| enabled | Fetches all the addons that are enabled, ignoring the disabled ones. |
| disabled | Fetches all the addons that are disabled, ignoring the enabled ones. |

#### Error Codes
| ErrorID | Cause of Error |
| :-: | :-: |
| 1 | The “type” parameter was set but empty |
| 3 | The “hash” parameter was an API key but the “type” parameter was not set |

#### Requests
```php
api.php?action=getAddons&hash=USERNAME:HASH
```
```php
api.php?action=getAddons&hash=API_KEY
```
```php
api.php?action=getAddons&type=TYPE&hash=USERNAME:HASH
```
```php
api.php?action=getAddons&type=TYPE&hash=API_KEY
```
#### Examples
```php
api.php?action=getAddons&hash=cadox8:JDJhJDEwJEd4U2xRQUNNTVJnTzFOM282anZYd08wRk1DTC52NFJtYWtDVHZaNHo1SUZvR0hzUVpLTkU2
```
```php
api.php?action=getAddons&hash=e65ef8da-ca6a-437c-ab8b-4b2e9e86cd10
```
```php
api.php?action=getAddons&type=enabled&hash=cadox8:JDJhJDEwJEd4U2xRQUNNTVJnTzFOM282anZYd08wRk1DTC52NFJtYWtDVHZaNHo1SUZvR0hzUVpLTkU2
```
```php
api.php?action=getAddons&type=enabled&hash=e65ef8da-ca6a-437c-ab8b-4b2e9e86cd10
```
#### Reply
```json
{
  "count": 3,
  "addons": [
    {
      "id": "xenCODE_KeywordsMeta",
      "title": "'Keywords' Meta Tag by xenCODE",
      "version": "1.0.0",
      "enabled": true,
      "url": "http:\/\/xenforo.com\/community\/resources\/authors\/mr-goodie2shoes.11736\/"
    },
    {
      "id": "8thos_bar_flex",
      "title": "8thos Bar for Flexile",
      "version": "1.5",
      "enabled": true,
      "url": ""
    },
    {
      "id": "RichUsernameEverywhere",
      "title": "Add Username Style to Last Post",
      "version": "1.0.1",
      "enabled": true,
      "url": "http:\/\/www.madnaoki.com"
    }
  ]
}
```

-----

### <a name="getActions" href="#getActions">Get Actions</a>
Returns a list of all the available actions and their permission levels.

| Action | Version | Supported |
| :-: | :-: | :-: |
| getActions | 1.0 | <a href="#per">performance</a> |

#### Request
```php
api.php?action=getActions
```

#### Reply
```json
{
   "authenticate":"public",
   "createalert":"api_key",
   "createconversation":"authenticated",
   "createconversationreply":"authenticated",
   "createpost":"authenticated",
   "createprofilepost":"authenticated",
   "createprofilepostcomment":"authenticated",
   "createthread":"authenticated",
   "deletepost":"authenticated",
   "deleteuser":"authenticated",
   "downgradeuser":"api_key",
   "editpost":"authenticated",
   "editthread":"authenticated",
   "edituser":"api_key",
   "getactions":"public",
   "getaddon":"administrator",
   "getaddons":"administrator",
   "getalerts":"private",
   "getavatar":"public",
   "getconversation":"private",
   "getconversations":"private",
   "getgroup":"public",
   "getnode":"public",
   "getnodes":"public",
   "getpost":"public",
   "getposts":"public",
   "getprofilepost":"authenticated",
   "getprofileposts":"authenticated",
   "getresource":"administrator",
   "getresources":"administrator",
   "getresourcecategories":"administrator",
   "getstats":"public",
   "getthread":"public",
   "getthreads":"public",
   "getuser":"authenticated",
   "getusers":"public",
   "getuserupgrade":"api_key",
   "getuserupgrades":"api_key",
   "login":"public",
   "logout":"public",
   "register":"api_key",
   "search":"public",
   "upgradeuser":"api_key"
}
```

-----

### <a name="getAlerts" href="#getAlerts">Get Alerts</a>
Grabs the alerts from the specified user, if type is not specified, default (recent alerts) is used instead.

**NOTE:**
>The “value” parameter will only work for the user itself and not on others users unless the permission parameter for the “getalerts” action is changed (default permission: private).

| Action | Version | Supported |
| :-: | :-: | :-: |
| getAlerts | 1.1 | <a href="#per">performance</a>, <a href="#grab">grab_as</a> |

#### Aditional Parameters
| Parameter value | Description |
| :-: | :-: |
| fetchPopupItems | Fetch alerts viewed in the last options:alertsPopupExpiryHours hours. |
| fetchRecent | Fetch alerts viewed in the last options:alertExpiryDays days. |
| fetchAll | Fetch alerts regardless of their view_date. |

For more information, see /library/XenForo/Model/Alert.php.

#### Error Codes
| ErrorID | Cause of Error |
| :-: | :-: |
| 1 | The “value” parameter was set but empty |
| 1 | The “type” parameter was set but empty |
| 3 | Neither of the “value” and “hash” parameters were set |
| 3 | The “hash” parameter was an API key but the “value” parameter was not set |
| 5 | The “value” parameter was not a valid user (not registered) |

#### Requests
```php
api.php?action=getAlerts&hash=USERNAME:HASH
```
```php
api.php?action=getAlerts&type=fetchAll&hash=USERNAME:HASH
```
```php
api.php?action=getAlerts&value=USERNAME&hash=USERNAME:HASH
```
```php
api.php?action=getAlerts&value=USERNAME&type=fetchAll&hash=USERNAME:HASH
```
```php
api.php?action=getAlerts&value=USERNAME&hash=API_KEY
```
```php
api.php?action=getAlerts&value=USERNAME&type=fetchAll&hash=API_KEY
```
#### Examples
```php
api.php?action=getAlerts&hash=Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08
```
```php
api.php?action=getAlerts&type=fetchAll&hash=Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08
```
```php
api.php?action=getAlerts&value=JohnDoe&hash=Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08
```
```php
api.php?action=getAlerts&value=JohnDoe&type=fetchAll&hash=Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08
```
```php
api.php?action=getAlerts&value=JohnDoe&hash=d8e8fca2dc0f896fd7cb4cb0031ba249
```
```php
api.php?action=getAlerts&value=JohnDoe&type=fetchAll&hash=d8e8fca2dc0f896fd7cb4cb0031ba249
```
#### Reply
```json
{
   "alerts":{
      "563926":{
         "alert_id":563926,
         "alerted_user_id":1,
         "content_type":"user",
         "content_id":1,
         "action":"following",
         "event_date":1359927097,
         "view_date":0,
         "extra_data":"",
         "alert_handler_class":"XenForo_AlertHandler_User",
         "content":{
            "user_id":1,
            "username":"cadox8",
            "email":"cadox8@gmail.com",
            "gender":"",
            "custom_title":"",
            "language_id":1,
            "style_id":8,
            "timezone":"Europe\/Madrid",
            "visible":1,
            "user_group_id":3,
            "secondary_group_ids":"2,4,7",
            "display_style_group_id":3,
            "permission_combination_id":45,
            "message_count":135,
            "conversations_unread":0,
            "register_date":1308798946,
            "last_activity":1359841741,
            "trophy_points":28,
            "alerts_unread":1,
            "avatar_date":1340917178,
            "avatar_width":90,
            "avatar_height":90,
            "gravatar":"",
            "user_state":"valid",
            "is_moderator":1,
            "is_admin":1,
            "is_banned":0,
            "like_count":47,
            "warning_points":0,
            "mood_id":70,
            "friend_count":0,
            "personal_friend_count":0
         },
         "user":{
            "user_id":7252,
            "username":"Jane Doe",
            "gender":"female",
            "gravatar":"",
            "avatar_date":1359926902
         },
         "new":true,
         "unviewed":true
      }
   },
   "alertHandlers":{
      "XenForo_AlertHandler_User":{

      }
   }
}
```

-----

### <a name="getAvatar" href="#getAvatar">Get Avatar</a>
Returns the avatar of user specified by the “value” parameter, if size is not specified or unknown, default (medium) is used instead.

**NOTE:**
> Only usernames, user ID’s and e-mails can be used for the “value” parameter.

| Action | Version | Supported |
| :-: | :-: | :-: |
| getAvatar | 1.0 | <a href="#per">performance</a>, <a href="#grab">grab_as</a> |

#### Aditional Parameters
| Parameter value | Description |
| :-: | :-: |
| s | Small avatar (48px * 48px) |
| m | Medium avatar (96px * 96px) |
| l | Large avatar (192px * 192px) |

#### Error Codes
| ErrorID | Cause of Error |
| :-: | :-: |
| 1 | The “value” parameter was set but empty |
| 1 | The “size” parameter was set but empty |
| 3 | Neither of the “value” and “hash” parameters were set |
| 4 | The “value” parameter is not a registered user |

#### Requests
```php
api.php?action=getAvatar&hash=USERNAME:HASH
```
```php
api.php?action=getAvatar&size=SIZE&hash=USERNAME:HASH
```
```php
api.php?action=getAvatar&value=USERNAME&hash=USERNAME:HASH
```
```php
api.php?action=getAvatar&value=USERNAME&hash=API_KEY
```
```php
api.php?action=getAvatar&value=USERNAME&size=SIZE&hash=USERNAME:HASH
```
```php
api.php?action=getAvatar&value=USERNAME&size=SIZE&hash=API_KEY
```
#### Examples
```php
api.php?action=getAvatar&hash=Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15dc15b0f00a08
```
```php
api.php?action=getAvatar&size=M&hash=Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08
```
```php
api.php?action=getAvatar&value=Contex&hash=Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08
```
```php
api.php?action=getAvatar&value=Contex&hash=d8e8fca2dc0f896fd7cb4cb0031ba249
```
```php
api.php?action=getAvatar&value=Contex&size=M&hash=Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08
```
```php
api.php?action=getAvatar&value=Contex&size=M&hash=d8e8fca2dc0f896fd7cb4cb0031ba249
```

#### Reply
```json
{
  "avatar":"http:\/\/192.168.1.2\/foro\/data\/avatars\/m\/0\/1.jpg?152768795"
}
```
