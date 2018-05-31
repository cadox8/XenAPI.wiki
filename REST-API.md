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
<pre>api.php?action=authenticate&username=<b>USERNAME</b>&password=<b>PASSWORD</b></pre>
#### Example
<pre>api.php?action=authenticate&username=<b>cadox8</b>&password=<b>password</b></pre>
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
<pre>api.php?action=editUser&user=<b>USERNAME</b>&<b>FIELD</b>=<b>EDIT_VALUE</b>&hash=<b>API_KEY</b></pre>
#### Example
<pre>api.php?action=editUser&user=<b>cadox8</b>&<b>username</b>=<b>NewUsername</b>&hash=<b>e65ef8da-ca6a-437c-ab8b-4b2e9e86cd10</b></pre>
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
<pre>api.php?action=getAddon&value=<b>ADDON_ID</b>&hash=<b>USERNAME:HASH</b>

api.php?action=getAddon&value=<b>ADDON_ID</b>&hash=<b>API_KEY</b></pre>
#### Examples
<pre>api.php?action=getAddon&value=<b>PostRating</b>&hash=<b>cadox8:JDJhJDEwJEd4U2xRQUNNTVJnTzFOM282anZYd08wRk1DTC52NFJtYWtDVHZaNHo1SUZvR0hzUVpLTkU2</b>

api.php?action=getAddon&value=<b>PostRating</b>&hash=<b>e65ef8da-ca6a-437c-ab8b-4b2e9e86cd10</b></pre>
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
