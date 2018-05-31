This wiki is outdated and does not contain every feature (as they're not documented), feel free to open an issue if you have any questions.

h2. <a name="toc" href="#toc">Table of Contents</a>
* "Summary of actions":#actions
* "Error Codes":#error-codes
* "User Error Codes":#user-error-codes
* "Additional Parameters":#additional-parameters
* "More information about each action":#more-information-about-each-action

Here's a complete list of all the different actions and their response.

For these examples I'm using these the following values:

|_. Username | Contex |
|_. User Hash | 9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08 |
|_. API Key | d8e8fca2dc0f896fd7cb4cb0031ba249 |

h2. <a name="actions" href="#actions">Summary of actions</a>

|_. Action Name |_. Version Added |_. "Parameters Supported":#additional-parameters |_. Summary |_. Notes |
| "authenticate":#authenticate | 1.0 | "performance":#parameter-performance | Authenticates the user and returns the hash that the user has to use for future requests | |
| "createAlert":#createAlert | 1.4 | "performance":#parameter-performance | Creates an alert for the specified user | Missing documentation |
| "createConversation":#createConversation | 1.4 | "performance":#parameter-performance, "grab_as":#parameter-grab_as | Creates a conversation as the specified user | Missing documentation |
| "createConversationReply":#createConversationReply | 1.4 | "performance":#parameter-performance, "grab_as":#parameter-grab_as | Creates a conversation reply as the specified user | Missing documentation |
| "createPost":#createPost | 1.4 | "performance":#parameter-performance, "grab_as":#parameter-grab_as | Creates a new post as the specified user | Partial documentation |
| "editPost":#editPost | ? | "performance":#parameter-performance, "grab_as":#parameter-grab_as,"post_id":#parameter-post_id, "thread_id":#parameter-thread_id, "message":#parameter-message | Edit existing post | Missing documentation |
| "createProfilePost":#createProfilePost | 1.4 | "performance":#parameter-performance, "grab_as":#parameter-grab_as | Creates a new profile post as the specified user | Missing documentation |
| "createProfilePostComment":#createProfilePostComment | 1.4 | "performance":#parameter-performance, "grab_as":#parameter-grab_as | Creates a new profile post comment as the specified user | Missing documentation |
| "createThread":#createThread | 1.4 | "performance":#parameter-performance, "grab_as":#parameter-grab_as, "node_id":#parameter-node_id, "prefix_id":#parameter-prefix_id, "title":#parameter-title, "message":#parameter-message | Creates a new thread and first post as the specified user | Missing documentation |
| "editThread":#createThread | ? | "performance":#parameter-performance, "grab_as":#parameter-grab_as, "thread_id":#parameter-thread_id, "node_id":#parameter-node_id, "prefix_id":#parameter-prefix_id, "title":#parameter-title, "discussion_open":#parameter-discussion_open, "sticky":#parameter-sticky | Edit existing thread | Missing documentation |
| "editUser":#editUser | 1.3 | "performance":#parameter-performance | Edits a XenForo user | |
| "deletePost":#deletePost | 1.4 | "performance":#parameter-performance | Deletes a post as the specified user | Missing documentation |
| "getAddon":#getAddon | 1.2 | "performance":#parameter-performance | Returns any relevant information about the specified addon | |
| "getAddons":#getAddons | 1.2 | "performance":#parameter-performance | Returns a list of the installed addons | |
| "getActions":#getActions | 1.0 | "performance":#parameter-performance | Returns a list of all the available actions and their permission levels | |
| "getAlerts":#getAlerts | 1.1 | "performance":#parameter-performance, "grab_as":#parameter-grab_as | Returns the alerts of the specified user | |
| "getAvatar":#getAvatar | 1.0 | "performance":#parameter-performance, "grab_as":#parameter-grab_as | Returns the avatar of the specified user | |
| "getConversation":#getConversation | 1.4 | "performance":#parameter-performance | Returns the specified conversation | Missing documentation |
| "getConversations":#getConversations | 1.3 | "performance":#parameter-performance, "limit":#parameter-limit, "grab_as":#parameter-grab_as | Returns the conversations of the specified user | |
| "getGroup":#getGroup| 1.0 | "performance":#parameter-performance | Returns any relevant information about the specified group | |
| "getNode":#getNode | 1.3.1 | "performance":#parameter-performance | Returns any relevant information about the specified node | |
| "getNodes":#getNodes | 1.3.1 | "performance":#parameter-performance, "limit":#parameter-limit | Returns a list of the nodes | |
| "getPost":#getPost | 1.3 | "performance":#parameter-performance, "grab_as":#parameter-grab_as | Returns any relevant information about the specified post | |
| "getPosts":#getPosts | 1.3 | "performance":#parameter-performance, "grab_as":#parameter-grab_as, "order_by":#parameter-order_by, "order":#parameter-order, "limit":#parameter-limit | Returns a list of posts | |
| "getProfilePost":#getProfilePost | 1.3 | "performance":#parameter-performance, "grab_as":#parameter-grab_as | Returns any relevant information about the specified profile post | |
| "getProfilePosts":#getProfilePosts | 1.3 | "performance":#parameter-performance, "grab_as":#parameter-grab_as, "order_by":#parameter-order_by, "order":#parameter-order, "limit":#parameter-limit | Returns a list of profile posts | |
| "getResource":#getResource | 1.2 | "performance":#parameter-performance | Returns any relevant information about the specified resource | |
| "getResources":#getResources | 1.2 | "performance":#parameter-performance | Returns a list of the resources | |
| "getResourceCategories":#getResourceCategories | 1.4 | "performance":#parameter-performance | Returns a list of resource categories | Missing documentation |
| "getStats":#getStats | 1.3 | "performance":#parameter-performance | Returns a list of relevant stats items | |
| "getThread":#getThread | 1.3 | "performance":#parameter-performance, "grab_as":#parameter-grab_as | Returns any relevant information about the specified thread | |
| "getThreads":#getThreads | 1.3 | "performance":#parameter-performance, "grab_as":#parameter-grab_as, "order_by":#parameter-order_by, "order":#parameter-order, "limit":#parameter-limit | Returns a list of threads | |
| "getUser":#getUser | 1.0 | "performance":#parameter-performance, "grab_as":#parameter-grab_as | Returns any relevant information about the specified user | |
| "getUsers":#getUsers | 1.0 | "performance":#parameter-performance, "order_by":#parameter-order_by, "order":#parameter-order, "limit":#parameter-limit | Searches through the usernames depending on the input | |
| "register":#register | 1.3 | "performance":#parameter-performance | Registers a user for the XenForo software | |

h2. <a name="error-codes" href="#error-codes">Error Codes</a>

|_. Error ID |_. Error Message |
| "*0*":#error-id-0 | <a name="error-id-0" />Unknown error |
| "*1*":#error-id-1 | <a name="error-id-1" />Argument: "{ERROR}", is empty/missing a value |
| "*2*":#error-id-2 | <a name="error-id-2" />"{ERROR}", is not a supported action |
| "*3*":#error-id-3 | <a name="error-id-3" />Missing argument: "{ERROR}" |
| "*4*":#error-id-4 | <a name="error-id-4" />{ERROR} found with the argument: "{ERROR2}" |
| "*5*":#error-id-5 | <a name="error-id-5" />Authentication error: "{ERROR}" |
| "*6*":#error-id-6 | <a name="error-id-6" />"{ERROR}" is not a valid {ERROR2} |
| "*7*":#error-id-7 | <a name="error-id-7" />Something went wrong when "{ERROR}": "{ERROR2}" |
| "*8*":#error-id-8 | <a name="error-id-8" />The request had no values set, available fields are: "({ERROR})" |
| "*9*":#error-id-9 | <a name="error-id-9" />You are not permitted to use the "{ERROR}" action on others (remove the value argument) |
| "*10*":#error-id-10 | <a name="error-id-10" />You do not have permission to use the "{ERROR}" action |
| "*11*":#error-id-11 | <a name="error-id-11" />"{ERROR}" is a supported action but there is no code for it yet |
| "*12*":#error-id-12 | <a name="error-id-12" />"{ERROR}" is a unknown request method |
| "*13*":#error-id-13 | <a name="error-id-13" />"{ERROR}" is not an installed addon |
| "*14*":#error-id-14 | <a name="error-id-14" />"{ERROR}" is not an author of any resources |
| "*15*":#error-id-15 | <a name="error-id-15" />Could not find a resource with ID "{ERROR}" |
| "*16*":#error-id-16 | <a name="error-id-16" />Could not find a required model to perform this request: "{ERROR}" |
| "*17*":#error-id-17 | <a name="error-id-17" />The API key has not been changed, make sure you use another API key before using this API. |
| "*18*":#error-id-18 | <a name="error-id-18" />"{ERROR} is a unknown permission name, the request was terminated. |
| "*19*":#error-id-19 | <a name="error-id-19" />Could not find a thread with ID "{ERROR}". |
| "*20*":#error-id-20 | <a name="error-id-20" />You do not have permissions to view {ERROR}. |
| "*21*":#error-id-21 | <a name="error-id-21" />The "{ERROR}" argument has to be a number. |
| "*22*":#error-id-22 | <a name="error-id-22" />The argument for "order_by", "{ERROR}", was not found in the list available order by list: "({ERROR2})". |
| "*22*":#error-id-23 | <a name="error-id-23" />The argument for "node_type", "{ERROR}", was not found in the list available node type list: "({ERROR2})". |

h2. <a name="user-error-codes" href="#user-error-codes">User Error Codes</a>

*NOTE:* To check for the specific user error id, check for the "user_error_id" of the response.
Example:
<pre><code>{
  "error": 7,
  "message": "Something went wrong when \"registering user\": \"User already exists\"",
  "user_error_id": 40,
  "user_error_field": "username",
  "user_error_key": "usernames_must_be_unique",
  "user_error_phrase": "Usernames must be unique. The specified username is already in use."
}</code></pre>

|_. User Error ID |_. Cause of error |
| "*0*":#user-error-id-0 | <a name="user-error-id-0" />Unknown registration error |
| "*1*":#user-error-id-1 | <a name="user-error-id-1" />Field was not recognised |
| "*2*":#user-error-id-2 | <a name="user-error-id-2" />Group not found |
| "*3*":#user-error-id-3 | <a name="user-error-id-3" />User data array was missing |
| "*4*":#user-error-id-4 | <a name="user-error-id-4" />The specified user is not registered |
| "*5*":#user-error-id-5 | <a name="user-error-id-5" />Invalid custom field array |
| "*6*":#user-error-id-6 | <a name="user-error-id-6" />Editing super admins is disabled |
| "*7*":#user-error-id-7 | <a name="user-error-id-7" />The add_groups parameter needs to be an array and have at least 1 item |
| "*8*":#user-error-id-8 | <a name="user-error-id-8" />The user is already a member of the group(s) |
| "*9*":#user-error-id-9 | <a name="user-error-id-9" />No values were changed |
| "*10*":#user-error-id-10 | <a name="user-error-id-10" />Missing required a required parameter |
| "*11*":#user-error-id-11 | <a name="user-error-id-11" />The remove_groups parameter needs to be an array and have at least 1 item |
| "*12*":#user-error-id-12 | <a name="user-error-id-12" />The user is not a member of the group(s) |
| "*30*":#user-error-id-30 | <a name="user-error-id-30" />Missing required registration fields |
| "*31*":#user-error-id-31 | <a name="user-error-id-31" />Password invalid |
| "*32*":#user-error-id-32 | <a name="user-error-id-32" />Name length is too short |
| "*33*":#user-error-id-33 | <a name="user-error-id-33" />Name length is too long |
| "*34*":#user-error-id-34 | <a name="user-error-id-34" />Name contains disallowed words |
| "*35*":#user-error-id-35 | <a name="user-error-id-35" />Name does not follow the required format |
| "*36*":#user-error-id-36 | <a name="user-error-id-36" />Name contains censored words |
| "*37*":#user-error-id-37 | <a name="user-error-id-37" />Name contains CTRL characters |
| "*38*":#user-error-id-38 | <a name="user-error-id-38" />Name contains comma |
| "*39*":#user-error-id-39 | <a name="user-error-id-39" />Name resembles an email |
| "*40*":#user-error-id-40 | <a name="user-error-id-40" />User already exists |
| "*41*":#user-error-id-41 | <a name="user-error-id-41" />Invalid email |
| "*42*":#user-error-id-42 | <a name="user-error-id-42" />Email already used |
| "*43*":#user-error-id-43 | <a name="user-error-id-43" />Email banned by administrator |
| "*44*":#user-error-id-44 | <a name="user-error-id-44" />Invalid timezone |
| "*45*":#user-error-id-45 | <a name="user-error-id-45" />Custom title contains censored words |
| "*46*":#user-error-id-46 | <a name="user-error-id-46" />Custom title contains disallowed words |
| "*47*":#user-error-id-47 | <a name="user-error-id-47" />Invalid date of birth |
| "*48*":#user-error-id-48 | <a name="user-error-id-48" />Cannot delete your own account |
| "*49*":#user-error-id-49 | <a name="user-error-id-49" />Field contained an invalid value |

h2. <a name="additional-parameters" href="#additional-parameters">Additional Parameters</a>

Additional parameters are parameters that can be added to each action.
Note that some actions might not support the parameter, for more information check the <a href="#actions">additional parameters list</a> for each action.

h3. <a name="summary-additional-parameters" href="#summary-additional-parameters">Summary of additional parameters</a>

|_. Parameter Name |_. Summary |
| "grab_as":#parameter-grab_as | Allows to grab the action as another user. |
| "performance":#parameter-performance | Adds performance related variables to the response. |
| "order_by":#parameter-order_by | Only allowed columns |
| "order":#parameter-order | Default: *descending* |
| "limit":#parameter-limit | Default: *10* |

h4. <a name="parameter-grab_as" href="#parameter-grab_as">grab_as</a>

Allows to grab the action as another user.

*NOTE:* This parameter gets ignored if an API key is not used. Usernames, emails and user ID's can be used for the *grab_as* parameter.

*<a name="parameter-grab_as-request" href="#parameter-grab_as-request">Request</a>:*
<pre>api.php?action=__ACTION__&hash=*__API_KEY__*&grab_as=*__USERNAME__*
</pre>

*<a name="parameter-grab_as-example" href="#parameter-grab_as-example">Example</a>:*
<pre>api.php?action=__getAlerts__&hash=*____d8e8fca2dc0f896fd7cb4cb0031ba249____*&grab_as=*__Contex__*
</pre>

h4. <a name="parameter-performance" href="#parameter-performance">performance</a>

Adds performance related variables to the response.

*<a name="parameter-performance-request" href="#parameter-performance-request">Request</a>:* api.php?performance
*<a name="parameter-performance-response" href="#parameter-performance-response">Response</a>:*
<pre><code>{
  "error": 3,
  "message": "Missing argument: \"hash\"",
  "execution_time": 0.0040709972381592
}</code></pre>

h4. <a name="parameter-order_by" href="#parameter-order_by">order_by</a>

Orders the results with the "order_by" parameter, check each action for more information about available order_by values.

*NOTE:* The value of the "order_by" parameter will be added to the response.

*<a name="parameter-order_by-error-codes" href="#parameter-order_by-error-codes">Error Codes</a>:*

|_. Error ID |_. Cause of error |
| "*1*":#error-id-1 | The "order_by" parameter was set but empty |
| "*22*":#error-id-22 | The "order_by" parameter was not found in the list of supported order_by parameters |

See "*Error Codes*":#error-codes for more information.

*<a name="parameter-order_by-requests" href="#parameter-order_by-requests">Requests</a>:*
<pre>api.php?action=__ACTION__&value=__VALUE__&hash=*__USERNAME:HASH__*&order_by=*__FIELD__*
api.php?action=__ACTION__&value=__VALUE__&hash=*__API_KEY__*&order_by=*__FIELD__*
</pre>

*<a name="parameter-order_by-examples" href="#parameter-order_by-examples">Examples</a>:*
<pre>api.php?action=__getUsers__&value=__Cont*__&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*&order_by=*__message_count__*
api.php?action=__getUsers__&value=__Cont*__&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*&order_by=*__message_count__*
</pre>

*<a name="parameter-order_by-response" href="#parameter-order_by-response">Response</a>:*
<pre><code>[
  {
    "user_id": 1,
    "username": "Contex",
    "message_count": 591
  },
  {
    "user_id": 3,
    "username": "ExampleUser",
    "message_count": 5
  }
]</code></pre>

h4. <a name="parameter-order" href="#parameter-order">order</a>

Orders the results with by the "order" parameter.

*NOTE:* This parameter requires the <a href="#parameter-order_by">order_by</a> parameter to be used as well, it will be ignored otherwise.
        The value for the "order" parameter will default back to "descending" if an invalid value is requested.

<a name="parameter-order-options" href="#parameter-order-options">Options for the "*__order__*" parameter are:</a>
* *d*/*desc*/*descending*: Orders the results in a descending order (10 -> 0).
* *a*/*asc*/*ascending*:   Orders the results in a ascending order (0 -> 10).

*<a name="parameter-order-requests" href="#parameter-order-requests">Requests</a>:*
<pre>api.php?action=__ACTION__&value=__VALUE__&hash=*__USERNAME:HASH__*&order_by=*__FIELD__*&order=*__ORDER__*
api.php?action=__ACTION__&value=__VALUE__&hash=*__API_KEY__*&order_by=*__FIELD__*&order=*__ORDER__*
</pre>

*<a name="parameter-order-examples" href="#parameter-order-examples">Examples</a>:*
<pre>api.php?action=__getUsers__&value=__Cont*__&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*&order_by=*__message_count__*&order=*__ASC__*
api.php?action=__getUsers__&value=__Cont*__&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*&order_by=*__message_count__*&order=*__ASC__*
</pre>

*<a name="parameter-order-response" href="#parameter-order-response">Response</a>:*
<pre><code>[
  {
    "user_id": 3,
    "username": "ExampleUser",
    "message_count": 5
  },
  {
    "user_id": 1,
    "username": "Contex",
    "message_count": 591
  }
]</code></pre>

h4. <a name="parameter-limit" href="#parameter-limit">limit</a>

Adds a limit of how many results should be returned.

*NOTE:* Default value for the limit is by default 100, unless stated otherwise.

*<a name="parameter-limit-error-codes" href="#parameter-limit-error-codes">Error Codes</a>:*

|_. Error ID |_. Cause of error |
| "*1*":#error-id-1 | The "limit" parameter was set but empty |
| "*21*":#error-id-21 | The "limit" parameter was not a number |

See "*Error Codes*":#error-codes for more information.

*<a name="parameter-limit-requests" href="#parameter-limit-requests">Requests</a>:*
<pre>api.php?action=__ACTION__&value=__VALUE__&hash=*__USERNAME:HASH__*&limit=*__LIMIT__*
api.php?action=__ACTION__&value=__VALUE__&hash=*__API_KEY__*&limit=*__LIMIT__*
</pre>

*<a name="parameter-limit-examples" href="#parameter-limit-examples">Examples</a>:*
<pre>api.php?action=__getUsers__&value=__Cont*__&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*&limit=*__1__*
api.php?action=__getUsers__&value=__Cont*__&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*&limit=*__1__*
</pre>

*<a name="parameter-limit-response" href="#parameter-limit-response">Response</a>:*
<pre><code>[
  {
    "user_id": 1,
    "username": "Contex",
    "message_count": 591
  }
]</code></pre>

h2. More information about each action

h4. <a name="authenticate" href="#authenticate">authenticate</a>

Authenticates the user and returns the hash that the user has to use for future requests.

*<a name="authenticate-error-codes" href="#authenticate-error-codes">Error Codes</a>:*

|_. Error ID |_. Cause of error |
| "*1*":#error-id-1 | The "username" parameter was set but empty |
| "*1*":#error-id-1 | The "password" parameter was set but empty |
| "*3*":#error-id-3 | The "username" parameter was not set |
| "*3*":#error-id-3 | The "password" parameter was not set |
| "*4*":#error-id-4 | The "username" parameter is not a registered user |
| "*5*":#error-id-5 | Wrong username or password |

See "*Error Codes*":#error-codes for more information.

*<a name="authenticate-request" href="#authenticate-request">Request</a>:* api.php?action=__authenticate__&username=*__USERNAME__*&password=*__PASSWORD__*
*<a name="authenticate-example" href="#authenticate-example">Example</a>:* api.php?action=__authenticate__&username=*__Contex__*&password=*__MyPassword__*
*<a name="authenticate-response" href="#authenticate-response">Response</a>:*
<pre><code>{
  "hash": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"
}</code></pre>

***

h4. <a name="editUser" href="#editUser">editUser</a>

Edit the specified user.

*NOTE:* Make sure this request is sent over a secure connection as you don't want a MIM attack of the password (password is sent in plain text).
This action also only works with an API key, any attempt on using this action without an API key will result in "*error id #10*":#error-id-10 being thrown.
If no values are changed, "*user error id #3*":#user-error-id-3 will be thrown.
The return response will depend on the values changed of the user.

*<a name="editUser-error-codes" href="#editUser-error-codes">Error Codes</a>:*

|_. Error ID |_. Cause of error |
| "*1*":#error-id-1 | The "user" parameter was set but empty |
| "*1*":#error-id-1 | The "x" parameter was set but empty |
| "*3*":#error-id-3 | The "user" parameter was not set |
| "*7*":#error-id-7 | The user edit failed, see "*user error codes*":#user-error-codes for more information |
| "*10*":#error-id-10 | API key was not used |

See "*Error Codes*":#error-codes for more information.

See "*User Error Codes*":#user-error-codes for more information regarding user editing related errors.

*<a name="editUser-required-parameters" href="#editUser-required-parameters">Required Parameters</a>:*

|_. Parameter Value |_. Description |_. Example |
| "*user*":#editUser-required-parameters-user | <a name="editUser-required-parameters-user" />The user. | Contex |

*<a name="editUser-additional-parameters" href="#editUser-additional-parameters">Additional Parameters</a>:*

|_. Parameter Value |_. Description |_. Example |
| "*username*":#editUser-parameters-username | <a name="editUser-parameters-username" />The username. | Contex |
| "*password*":#editUser-parameters-password | <a name="editUser-parameters-password" />The password. | MyPassword |
| "*email*":#editUser-parameters-email | <a name="editUser-parameters-email" />The email. | example@xenapi.net |
| "*group*":#editUser-parameters-group | <a name="editUser-parameters-group" />The group. | Registered |
| "*gender*":#editUser-parameters-gender | <a name="editUser-parameters-gender" />The gender. | male |
| "*custom_title*":#editUser-parameters-custom_title | <a name="editUser-parameters-custom_title" />The custom title. | The Owner |
| "*style_id*":#editUser-parameters-style_id | <a name="editUser-parameters-style_id" />The style ID. | 1 |
| "*timezone*":#editUser-parameters-timezone | <a name="editUser-parameters-timezone" />The timezone. | Europe\Berlin |
| "*visible*":#editUser-parameters-visible | <a name="editUser-parameters-visible" />If user is visible or not. | 1 |
| "*dob_day*":#editUser-parameters-dob_day | <a name="editUser-parameters-dob_day" />The date of birth day. | 27 |
| "*dob_month*":#editUser-parameters-dob_month | <a name="editUser-parameters-dob_month" />The date of birth month. | 12 |
| "*dob_year*":#editUser-parameters-dob_year | <a name="editUser-parameters-dob_year" />The date of birth year. | 1980 |
| "*user_state*":#editUser-parameters-user_state | <a name="editUser-parameters-user_state" />The user state. | valid |
| "*custom_fields*":#editUser-parameters-custom_fields | <a name="editUser-parameters-custom_fields" />The custom field(s) and value. | custom_field_1=custom_value_1,custom_field_2=custom_value_2 |
| "*add_groups*":#editUser-parameters-add_groups | <a name="editUser-parameters-add_groups" />Add the user to secondary group(s). | 5,6,9 |
| "*remove_groups*":#editUser-parameters-remove_groups | <a name="editUser-parameters-remove_groups" />Remove user from group(s). | 5,6 |
| "*trophy_points*":#editUser-parameters-trophy_points | <a name="editUser-parameters-trophy_points" />Amount of trophy points. | 5 |

See "*Additional Parameters*":#additional-parameters for more information.

*<a name="editUser-requests" href="#editUser-requests">Requests</a>:*
<pre>api.php?action=editUser&hash=*__API_KEY__*&user=*__API_KEY__*&*__FIELD__*=*__EDIT_VALUE__*</pre>

*<a name="editUser-examples" href="#editUser-examples">Examples</a>:*
<pre>api.php?action=editUser&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*&user=*__Contex__*&username=*__NewUsername__*</pre>

*<a name="editUser-response" href="#editUser-response">Response</a>:*
<pre>{"username":"NewUsername"}<code></code></pre>

***

h4. <a name="getAddon" href="#getAddon">getAddon</a>

Returns any relevant addon information about the specified by the "*__value__*" parameter.

*NOTE:* Only addon ID's can be used for the "*__value__*" parameter. Addon ID's can be found by using the '<a href="#getAddons">getAddons</a>' action.

*<a name="getAddon-error-codes" href="#getAddon-error-codes">Error Codes</a>:*

|_. Error ID |_. Cause of error |
| "*1*":#error-id-1 | The "value" parameter was set but empty |
| "*3*":#error-id-3 | Neither of the "value" and "hash" parameters were set |
| "*4*":#error-id-13 | The "value" parameter is not installed |

See "*Error Codes*":#error-codes for more information.

*<a name="getAddon-requests" href="#getAddon-requests">Requests</a>:*
<pre>api.php?action=__getAddon__&value=*__ADDON_ID__*&hash=*__USERNAME:HASH__*
api.php?action=__getAddon__&value=*__ADDON_ID__*&hash=*__API_KEY__*
</pre>

*<a name="getAddon-examples" href="#getAddon-examples">Examples</a>:*
<pre>api.php?action=__getAddon__&value=*__PostRating__*&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getAddon__&value=*__PostRating__*&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
</pre>

*<a name="getAddon-response" href="#getAddon-response">Response</a>:*
<pre><code>{
  "id": "PostRating",
  "title": "Post Ratings",
  "version": "1.5.0",
  "enabled": true,
  "url": "http:\/\/xenforo.com\/community\/resources\/post-ratings-taking-likes-to-the-next-level.410\/"
}</code></pre>

***

h4. <a name="getAddons" href="#getAddons">getAddons</a>

Returns all the installed addons, if type is not specified, default (all) is used instead.

<a name="getAddons-options" href="#getAddons-options">Options for the "*__type__*" parameter are:</a>
* *all*:      This is default, and will return all the addons, ignoring if they are installed or not.
* *enabled*:  Fetches all the addons that are enabled, ignoring the disabled ones.
* *disabled*: Fetches all the addons that are disabled, ignoring the enabled ones.

*<a name="getAddons-error-codes" href="#getAddons-error-codes">Error Codes</a>:*

|_. Error ID |_. Cause of error |
| "*1*":#error-id-1 | The "type" parameter was set but empty |
| "*3*":#error-id-3 | The "hash" parameter was an API key but the "type" parameter was not set |

See "*Error Codes*":#error-codes for more information.

*<a name="getAddons-requests" href="#getAddons-requests">Requests</a>:*
<pre>api.php?action=__getAddons__&hash=*__USERNAME:HASH__*
api.php?action=__getAddons__&hash=*__API_KEY__*
api.php?action=__getAddons__&type=*__TYPE__*&hash=*__USERNAME:HASH__*
api.php?action=__getAddons__&type=*__TYPE__*&hash=*__API_KEY__*
</pre>

*<a name="getAddons-examples" href="#getAddons-examples">Examples</a>:*
<pre>api.php?action=__getAddons__&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getAddons__&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
api.php?action=__getAddons__&type=*__enabled__*&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getAddons__&type=*__enabled__*&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
</pre>

*<a name="getAddons-response" href="#getAddons-response">Response</a>:*
<pre><code>{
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
}</code></pre>

***

h4. <a name="getActions" href="#getActions">getActions</a>

Returns a list of all the available actions and their permission levels.

*<a name="getActions-request" href="#getActions-request">Request</a>:* api.php?action=__getActions__
*<a name="getActions-response" href="#getActions-response">Response</a>:*
<pre><code>{
  "authenticate": "public",
  "createalert": "api_key",
  "createconversation": "authenticated",
  "createconversationreply": "authenticated",
  "createpost": "authenticated",
  "createprofilepost": "authenticated",
  "createprofilepostcomment": "authenticated",
  "createthread": "authenticated",
  "deletepost": "authenticated",
  "edituser": "api_key",
  "getactions": "public",
  "getaddon": "administrator",
  "getaddons": "administrator",
  "getalerts": "private",
  "getavatar": "public",
  "getconversation": "private",
  "getconversations": "private",
  "getgroup": "public",
  "getnode": "public",
  "getnodes": "public",
  "getpost": "public",
  "getposts": "public",
  "getprofilepost": "authenticated",
  "getprofileposts": "authenticated",
  "getresource": "administrator",
  "getresources": "administrator",
  "getresourcecategories": "administrator",
  "getstats": "public",
  "getthread": "public",
  "getthreads": "public",
  "getuser": "authenticated",
  "getusers": "public",
  "register": "api_key"
}</code></pre>

***

h4. <a name="getAlerts" href="#getAlerts">getAlerts</a>

Grabs the alerts from the specified user, if type is not specified, default (recent alerts) is used instead.

*NOTE:* The "*__value__*" parameter will only work for the user itself and not on others users unless the permission parameter for the "getalerts" action is changed (default permission: private).

<a name="getAlerts-options" href="#getAlerts-options">Options for the "*__type__*" parameter are:</a>
* *fetchPopupItems*: Fetch alerts viewed in the last options:alertsPopupExpiryHours hours.
* *fetchRecent*:     Fetch alerts viewed in the last options:alertExpiryDays days.
* *fetchAll*:        Fetch alerts regardless of their view_date.

For more information, see /library/XenForo/Model/Alert.php.

*<a name="getAlerts-error-codes" href="#getAlerts-error-codes">Error Codes</a>:*

|_. Error ID |_. Cause of error |
| "*1*":#error-id-1 | The "value" parameter was set but empty |
| "*1*":#error-id-1 | The "type" parameter was set but empty |
| "*3*":#error-id-3 | Neither of the "value" and "hash" parameters were set |
| "*3*":#error-id-3 | The "hash" parameter was an API key but the "value" parameter was not set |
| "*4*":#error-id-4 | The "value" parameter was not a valid user (not registered) |

See "*Error Codes*":#error-codes for more information.

*<a name="getAlerts-requests" href="#getAlerts-requests">Requests</a>:*
<pre>api.php?action=__getAlerts__&hash=*__USERNAME:HASH__*
api.php?action=__getAlerts__&type=*__fetchAll__*&hash=*__USERNAME:HASH__*
api.php?action=__getAlerts__&value=*__USERNAME__*&hash=*__USERNAME:HASH__*
api.php?action=__getAlerts__&value=*__USERNAME__*&type=*__fetchAll__*&hash=*__USERNAME:HASH__*
api.php?action=__getAlerts__&value=*__USERNAME__*&hash=*__API_KEY__*
api.php?action=__getAlerts__&value=*__USERNAME__*&type=*__fetchAll__*&hash=*__API_KEY__*
</pre>

*<a name="getAlerts-examples" href="#getAlerts-examples">Examples</a>:*
<pre>api.php?action=__getAlerts__&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getAlerts__&type=*__fetchAll__*&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getAlerts__&value=*__JohnDoe__*&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getAlerts__&value=*__JohnDoe__*&type=*__fetchAll__*&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getAlerts__&value=*__JohnDoe__*&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
api.php?action=__getAlerts__&value=*__JohnDoe__*&type=*__fetchAll__*&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
</pre>

*<a name="getAlerts-response" href="#getAlerts-response">Response</a>:*
<pre><code>{
  "alerts": {
    "563926": {
      "alert_id": 563926,
      "alerted_user_id": 1,
      "content_type": "user",
      "content_id": 1,
      "action": "following",
      "event_date": 1359927097,
      "view_date": 0,
      "extra_data": "",
      "alert_handler_class": "XenForo_AlertHandler_User",
      "content": {
        "user_id": 1,
        "username": "Contex",
        "email": "contex@xenapi.net",
        "gender": "",
        "custom_title": "",
        "language_id": 1,
        "style_id": 8,
        "timezone": "America\/Los_Angeles",
        "visible": 1,
        "user_group_id": 3,
        "secondary_group_ids": "2,4,7",
        "display_style_group_id": 3,
        "permission_combination_id": 45,
        "message_count": 135,
        "conversations_unread": 0,
        "register_date": 1308798946,
        "last_activity": 1359841741,
        "trophy_points": 28,
        "alerts_unread": 1,
        "avatar_date": 1340917178,
        "avatar_width": 90,
        "avatar_height": 90,
        "gravatar": "",
        "user_state": "valid",
        "is_moderator": 1,
        "is_admin": 1,
        "is_banned": 0,
        "like_count": 47,
        "warning_points": 0,
        "mood_id": 70,
        "friend_count": 0,
        "personal_friend_count": 0
      },
      "user": {
        "user_id": 7252,
        "username": "Jane Doe",
        "gender": "female",
        "gravatar": "",
        "avatar_date": 1359926902
      },
      "new": true,
      "unviewed": true
    }
  },
  "alertHandlers": {
    "XenForo_AlertHandler_User": {
      
    }
  }
}</code></pre>

***

h4. <a name="getAvatar" href="#getAvatar">getAvatar</a>

Returns the avatar of user specified by the "*__value__*" parameter, if *__size__* is not specified or unknown, default (medium) is used instead.

<a name="getAvatar-options" href="#getAvatar-options">Options for the "*__size__*" parameter are:</a>
* *s*: Small avatar (48px * 48px)
* *m*: Medium avatar (96px * 96px)
* *l*: Large avatar (192px * 192px)

*NOTE:* Only usernames, user ID's and e-mails can be used for the "*__value__*" parameter. 

*<a name="getAvatar-error-codes" href="#getAvatar-error-codes">Error Codes</a>:*

|_. Error ID |_. Cause of error |
| "*1*":#error-id-1 | The "value" parameter was set but empty |
| "*1*":#error-id-1 | The "size" parameter was set but empty |
| "*3*":#error-id-3 | Neither of the "value" and "hash" parameters were set |
| "*4*":#error-id-4 | The "value" parameter is not a registered user |

See "*Error Codes*":#error-codes for more information.

*<a name="getAvatar-requests" href="#getAvatar-requests">Requests</a>:*
<pre>api.php?action=__getAvatar__&hash=*__USERNAME:HASH__*
api.php?action=__getAvatar__&size=*__SIZE__*&hash=*__USERNAME:HASH__*
api.php?action=__getAvatar__&value=*__USERNAME__*&hash=*__USERNAME:HASH__*
api.php?action=__getAvatar__&value=*__USERNAME__*&hash=*__API_KEY__*
api.php?action=__getAvatar__&value=*__USERNAME__*&size=*__SIZE__*&hash=*__USERNAME:HASH__*
api.php?action=__getAvatar__&value=*__USERNAME__*&size=*__SIZE__*&hash=*__API_KEY__*
</pre>

*<a name="getAvatar-examples" href="#getAvatar-examples">Examples</a>:*
<pre>api.php?action=__getAvatar__&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15dc15b0f00a08__*
api.php?action=__getAvatar__&size=*__M__*&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getAvatar__&value=*__Contex__*&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getAvatar__&value=*__Contex__*&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
api.php?action=__getAvatar__&value=*__Contex__*&size=*__M__*&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getAvatar__&value=*__Contex__*&size=*__M__*&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
</pre>

*<a name="getAvatar-response" href="#getAvatar-response">Response</a>:*
<pre><code>{
  "avatar": "http:\/\/www.xenapi.net\/data\/avatars\/m\/0\/1.jpg?1363566951"
}</code></pre>

***

h4. <a name="getConversations" href="#getConversations">getConversations</a>

Grabs the alerts from the specified user, if type is not specified, default (recent alerts) is used instead.

*NOTE:* The "*__value__*" parameter will only work for the user itself and not on others users unless the permission parameter for the "getConversations" action is changed (default permission: private).

*<a name="getConversations-error-codes" href="#getConversations-error-codes">Error Codes</a>:*

|_. Error ID |_. Cause of error |
| "*1*":#error-id-1 | The "value" parameter was set but empty |
| "*1*":#error-id-1 | The "type" parameter was set but empty |
| "*3*":#error-id-3 | Neither of the "value" and "hash" parameters were set |
| "*3*":#error-id-3 | The "hash" parameter was an API key but the "value" parameter was not set |
| "*4*":#error-id-4 | The "value" parameter was not a valid user (not registered) |

See "*Error Codes*":#error-codes for more information.

*<a name="getConversations-requests" href="#getConversations-requests">Requests</a>:*
<pre>api.php?action=__getConversations__&hash=*__USERNAME:HASH__*
api.php?action=__getConversations__&value=*__USERNAME__*&hash=*__USERNAME:HASH__*
api.php?action=__getConversations__&value=*__USERNAME__*&hash=*__API_KEY__*
</pre>

*<a name="getConversations-examples" href="#getConversations-examples">Examples</a>:*
<pre>api.php?action=__getConversations__&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getConversations__&value=*__USERNAME__*&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getConversations__&value=*__USERNAME__*&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
</pre>

*<a name="getConversations-response" href="#getConversations-response">Response</a>:*
<pre><code>{
  "count": 1,
  "conversations": {
    "4505": {
      "conversation_id": 4505,
      "title": "Conversation Message Title",
      "user_id": 1,
      "username": "Contex",
      "start_date": 1367619271,
      "open_invite": 0,
      "conversation_open": 1,
      "reply_count": 7,
      "recipient_count": 3,
      "first_message_id": 103319,
      "last_message_date": 1367707687,
      "last_message_id": 104208,
      "last_message_user_id": 7917,
      "last_message_username": "Example User",
      "owner_user_id": 1,
      "is_unread": 0,
      "email": "example@xenapi.net",
      "gender": "",
      "custom_title": "",
      "language_id": 1,
      "style_id": 5,
      "timezone": "Europe\/Amsterdam",
      "visible": 1,
      "user_group_id": 3,
      "secondary_group_ids": "2,7",
      "display_style_group_id": 3,
      "permission_combination_id": 63,
      "message_count": 591,
      "conversations_unread": 9,
      "register_date": 1333977020,
      "last_activity": 1368121594,
      "trophy_points": 63,
      "alerts_unread": 0,
      "avatar_date": 1363566951,
      "avatar_width": 192,
      "avatar_height": 192,
      "gravatar": "",
      "user_state": "valid",
      "is_moderator": 1,
      "is_admin": 1,
      "is_banned": 0,
      "like_count": 146,
      "warning_points": 0,
      "recipient_state": "active",
      "last_read_date": 1367707687,
      "message": "First conversation message"
    }
  }
}</code></pre>

***

h4. <a name="getGroup" href="#getGroup">getGroup</a>

Returns any relevant group information about the specified by the "*__value__*" parameter.

*NOTE:* Only group titles, user titles and group ID's can be used for the "*__value__*" parameter.

*<a name="getGroup-error-codes" href="#getGroup-error-codes">Error Codes</a>:*

|_. Error ID |_. Cause of error |
| "*1*":#error-id-1 | The "value" parameter was set but empty |
| "*3*":#error-id-3 | Neither of the "value" and "hash" parameters were set |
| "*4*":#error-id-7 | The "value" parameter is not a valid group title/group id |

See "*Error Codes*":#error-codes for more information.

*<a name="getGroup-requests" href="#getGroup-requests">Requests</a>:*
<pre>api.php?action=__getGroup__&value=__GROUP_ID__&hash=*__USERNAME:HASH__*
api.php?action=__getGroup__&value=__GROUP_ID__&hash=*__API_KEY__*
api.php?action=__getGroup__&value=__GROUP_TITLE__&hash=*__USERNAME:HASH__*
api.php?action=__getGroup__&value=__GROUP_TITLE__&hash=*__API_KEY__*
</pre>

*<a name="getGroup-examples" href="#getGroup-examples">Examples</a>:*
<pre>api.php?action=__getGroup__&value=__2__&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getGroup__&value=__2__&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
api.php?action=__getGroup__&value=__Registered__&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getGroup__&value=__Registered__&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
</pre>

*<a name="getGroup-response" href="#getGroup-response">Response</a>:*
<pre><code>{
  "user_group_id": 2,
  "title": "Registered",
  "display_style_priority": 0,
  "username_css": "",
  "user_title": ""
}</code></pre>

***

h4. <a name="getNode" href="#getNode">getNode</a>

Returns any relevant node information about the specified by the "*__value__*" parameter.

*NOTE:* Only node ID's can be used for the "*__value__*" parameter. Node ID's can be found by using the '<a href="#getNodes">getNodes</a>' action.
Note that the response also depends on what kind of type the node is.

*<a name="getNode-error-codes" href="#getNode-error-codes">Error Codes</a>:*

|_. Error ID |_. Cause of error |
| "*1*":#error-id-1 | The "value" parameter was set but empty |
| "*3*":#error-id-3 | Neither of the "value" and "hash" parameters were set |
| "*19*":#error-id-19 | The "value" node could not be found |
| "*20*":#error-id-20 | The "value" node was found but the user has no permission to view the node |

See "*Error Codes*":#error-codes for more information.

*<a name="getNode-requests" href="#getNode-requests">Requests</a>:*
<pre>api.php?action=__getNode__&value=*__NODE_ID__*&hash=*__USERNAME:HASH__*
api.php?action=__getNode__&value=*__NODE_ID__*&hash=*__API_KEY__*
</pre>

*<a name="getNode-examples" href="#getNode-examples">Examples</a>:*
<pre>api.php?action=__getNode__&value=*__3__*&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getNode__&value=*__3__*&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
</pre>

*<a name="getNode-responses" href="#getNode-responses">Responses</a>*

*<a name="getNode-response-category" href="#getNode-response-category">Category Response</a>:*
<pre><code>{
  "node_id": 3,
  "title": "Main Category",
  "description": "",
  "node_name": null,
  "node_type_id": "Category",
  "parent_node_id": 0,
  "display_order": 1,
  "display_in_list": 1,
  "lft": 1,
  "rgt": 4,
  "depth": 0,
  "style_id": 0,
  "effective_style_id": 0
}</code></pre>

*<a name="getNode-response-link_forum" href="#getNode-response-link_forum">Link Forum Response</a>:*
<pre><code>{
  "node_id": 3,
  "title": "Link test",
  "description": "",
  "node_name": null,
  "node_type_id": "LinkForum",
  "parent_node_id": 0,
  "display_order": 1,
  "display_in_list": 1,
  "lft": 13,
  "rgt": 14,
  "depth": 0,
  "style_id": 0,
  "effective_style_id": 0,
  "link_url": "xenapi.net",
  "redirect_count": 0
}</code></pre>

*<a name="getNode-response-page" href="#getNode-response-page">Page Response</a>:*
<pre><code>{
  "node_id": 3,
  "title": "Page Title",
  "description": "",
  "node_name": "Page Test",
  "node_type_id": "Page",
  "parent_node_id": 0,
  "display_order": 1,
  "display_in_list": 1,
  "lft": 9,
  "rgt": 10,
  "depth": 0,
  "style_id": 0,
  "effective_style_id": 0,
  "publish_date": 1368717205,
  "modified_date": 1368717205,
  "view_count": 0,
  "log_visits": 0,
  "list_siblings": 0,
  "list_children": 0,
  "callback_class": "",
  "callback_method": ""
}</code></pre>

***

h4. <a name="getNodes" href="#getNodes">getNodes</a>

Returns a list of nodes.

*NOTE:* Permissions come into play if you use user hashes for the request, meaning that nodes will skipped if the user does not have permissions to view the node.
Limit is by default 10, you can change this by using the <a href="#parameter-limit">limit</a> parameter.

*<a name="getNodes-error-codes" href="#getNodes-error-codes">Error Codes</a>:*

|_. Error ID |_. Cause of error |
| "*1*":#error-id-1 | The "node_type" parameter was set but empty |
| "*23*":#error-id-23 | The "node_type" parameter was not found in the list of supported node types |

See "*Error Codes*":#error-codes for more information.

*<a name="getNodes-additional-parameters" href="#getNodes-additional-parameters">Additional Parameters</a>:*

<a name="getNodes-parameters-node_type" href="#getNodes-parameters-node_type">node_type:</a>

Allows to grab the nodes by type.

|_. Parameter Value |_. Summary |
| "*all*":#getNodes-parameters-node_type-all | <a name="getNodes-parameters-node_type-all" />All the nodes, this is the default option. |
| "*category*":#getNodes-parameters-node_type-category | <a name="getNodes-parameters-node_type-category" />All the categories. |
| "*linkforum*":#getNodes-parameters-node_type-linkforum | <a name="getNodes-parameters-node_type-linkforum" />All the link forums. |
| "*forum*":#getNodes-parameters-node_type-forum | <a name="getNodes-parameters-node_type-forum" />All the forums. |
| "*page*":#getNodes-parameters-node_type-page | <a name="getNodes-parameters-node_type-page" />All the pages. |

See "*Additional Parameters*":#additional-parameters for more information.

*<a name="getNodes-requests" href="#getNodes-requests">Requests</a>:*
<pre>api.php?action=__getNodes__&hash=*__USERNAME:HASH__*
api.php?action=__getNodes__&hash=*__API_KEY__*
</pre>

*<a name="getNodes-examples" href="#getNodes-examples">Examples</a>:*
<pre>api.php?action=__getNodes__&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getNodes__&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
</pre>

*<a name="getNodes-response" href="#getNodes-response">Response</a>:*
<pre><code>{
  "count": 4,
  "nodes": {
    "1": {
      "node_id": 1,
      "title": "Main Category",
      "description": "",
      "node_name": null,
      "node_type_id": "Category",
      "parent_node_id": 0,
      "display_order": 1,
      "display_in_list": 1,
      "lft": 1,
      "rgt": 4,
      "depth": 0,
      "style_id": 0,
      "effective_style_id": 0
    },
    "2": {
      "node_id": 2,
      "title": "Main Forum",
      "description": "",
      "node_name": null,
      "node_type_id": "Forum",
      "parent_node_id": 1,
      "display_order": 1,
      "display_in_list": 1,
      "lft": 2,
      "rgt": 3,
      "depth": 1,
      "style_id": 0,
      "effective_style_id": 0,
      "discussion_count": 0,
      "message_count": 0,
      "last_post_id": 0,
      "last_post_date": 0,
      "last_post_user_id": 0,
      "last_post_username": "",
      "last_thread_title": "",
      "moderate_messages": 0,
      "allow_posting": 1,
      "count_messages": 1,
      "find_new": 1,
      "prefix_cache": "",
      "default_prefix_id": 0
    },
    "3": {
      "node_id": 3,
      "title": "Test",
      "description": "",
      "node_name": "Test",
      "node_type_id": "Page",
      "parent_node_id": 0,
      "display_order": 1,
      "display_in_list": 1,
      "lft": 9,
      "rgt": 10,
      "depth": 0,
      "style_id": 0,
      "effective_style_id": 0,
      "publish_date": 1368717205,
      "modified_date": 1368717205,
      "view_count": 0,
      "log_visits": 0,
      "list_siblings": 0,
      "list_children": 0,
      "callback_class": "",
      "callback_method": ""
    },
    "4": {
      "node_id": 4,
      "title": "Link test",
      "description": "",
      "node_name": null,
      "node_type_id": "LinkForum",
      "parent_node_id": 0,
      "display_order": 1,
      "display_in_list": 1,
      "lft": 13,
      "rgt": 14,
      "depth": 0,
      "style_id": 0,
      "effective_style_id": 0,
      "link_url": "xenapi.net",
      "redirect_count": 0
    }
  }
}</code></pre>

***

h4. <a name="getPost" href="#getPost">getPost</a>

Returns any relevant post information about the specified by the "*__value__*" parameter.

*NOTE:* Only post ID's can be used for the "*__value__*" parameter. Post ID's can be found by using the '<a href="#getPosts">getPosts</a>' action.

*<a name="getPost-error-codes" href="#getPost-error-codes">Error Codes</a>:*

|_. Error ID |_. Cause of error |
| "*1*":#error-id-1 | The "value" parameter was set but empty |
| "*3*":#error-id-3 | Neither of the "value" and "hash" parameters were set |
| "*19*":#error-id-19 | The "value" post could not be found |
| "*20*":#error-id-20 | The "value" post was found but the user has no permission to view the post |

See "*Error Codes*":#error-codes for more information.

*<a name="getPost-requests" href="#getPost-requests">Requests</a>:*
<pre>api.php?action=__getPost__&value=*__POST_ID__*&hash=*__USERNAME:HASH__*
api.php?action=__getPost__&value=*__POST_ID__*&hash=*__API_KEY__*
</pre>

*<a name="getPost-examples" href="#getPost-examples">Examples</a>:*
<pre>api.php?action=__getPost__&value=*__1337__*&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getPost__&value=*__1337__*&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
</pre>

*<a name="getPost-response" href="#getPost-response">Response</a>:*
<pre><code>{
  "post_id": 1337,
  "thread_id": 1778,
  "user_id": 1,
  "username": "Contex",
  "post_date": 1363518242,
  "message": "Post contents",
  "ip_id": 440223,
  "message_state": "visible",
  "attach_count": 0,
  "position": 8,
  "likes": 4,
  "like_users": "a:4:{i:0;a:2:{s:7:\"user_id\";i:3853;s:8:\"username\";s:9:\"ExampleUser1\";}i:1;a:2:{s:7:\"user_id\";i:3803;s:8:\"username\";s:10:\"ExampleUser2\";}i:2;a:2:{s:7:\"user_id\";i:656;s:8:\"username\";s:12:\"ExampleUser3\";}i:3;a:2:{s:7:\"user_id\";i:5981;s:8:\"username\";s:6:\"ExampleUser4\";}}",
  "warning_id": 0,
  "warning_message": "",
  "node_id": 49,
  "title": "Thread Title",
  "node_title": "Node Title",
  "absolute_url":"http:\/\/xenapi.net\/index.php?posts\/1337\/"
}</code></pre>

***

h4. <a name="getPosts" href="#getPosts">getPosts</a>

Returns a list of posts.

*NOTE:* Permissions come into play if you use user hashes for the request, meaning that posts will skipped if the user does not have permissions to view the thread.
Limit is by default 10, you can change this by using the <a href="#parameter-limit">limit</a> parameter.
Make note that this will also grab the first posts in a thread (position 0).

*<a name="getPosts-error-codes" href="#getPosts-error-codes">Error Codes</a>:*

|_. Error ID |_. Cause of error |
| "*1*":#error-id-1 | The "author" parameter was set but empty |
| "*1*":#error-id-1 | The "node_id" parameter was set but empty |
| "*1*":#error-id-1 | The "thread_id" parameter was set but empty |
| "*4*":#error-id-4 | The "author" parameter is not a registered user |
| "*4*":#error-id-4 | Could not find any nodes with the "node_id" parameter |
| "*4*":#error-id-4 | Could not find any threads with the "thread_id" parameter |
| "*21*":#error-id-21 | The "node_id" parameter was not a number |
| "*21*":#error-id-21 | The "thread_id" parameter was not a number |

See "*Error Codes*":#error-codes for more information.

*<a name="getPosts-additional-parameters" href="#getPosts-additional-parameters">Additional Parameters</a>:*

<a name="getPosts-parameters-order_by" href="#getPosts-parameters-order_by">order_by:</a>

Allows to order the response by a specific field.

|_. Parameter Value |_. Summary |
| "*post_id*":#getPosts-parameters-order_by-post_id | <a name="getPosts-parameters-order_by-post_id" />Post ID. |
| "*thread_id*":#getPosts-parameters-order_by-thread_id | <a name="getPosts-parameters-order_by-thread_id" />Thread ID. |
| "*user_id*":#getPosts-parameters-order_by-user_id | <a name="getPosts-parameters-order_by-user_id" />User ID. |
| "*username*":#getPosts-parameters-order_by-username | <a name="getPosts-parameters-order_by-username" />Author username. |
| "*attach_count*":#getPosts-parameters-order_by-attach_count | <a name="getPosts-parameters-order_by-attach_count" />Amount of attachments. |
| "*likes*":#getPosts-parameters-order_by-likes | <a name="getPosts-parameters-order_by-likes" />Amount of likes. |
| "*post_date*":#getPosts-parameters-order_by-post_date | <a name="getPosts-parameters-order_by-post_date" />Post date. |
| "*node_id*":#getPosts-parameters-order_by-node_id | <a name="getPosts-parameters-order_by-node_id" />Node ID. |

<a name="getPosts-parameters-author" href="#getPosts-parameters-author">author:</a>

Grabs all the posts made by a specific user.
Valid values are: usernames, user id's and user emails.

<a name="getPosts-parameters-thread_id" href="#getPosts-parameters-thread_id">thread_id:</a>

Grabs all the posts by a specific thread ID.
Valid value is only a thread ID.


<a name="getPosts-parameters-node_id" href="#getPosts-parameters-node_id">node_id:</a>

Grabs all the posts by a specific node ID.
Valid value is only a node ID.

See "*Additional Parameters*":#additional-parameters for more information.

*<a name="getPosts-requests" href="#getPosts-requests">Requests</a>:*
<pre>api.php?action=__getPosts__&hash=*__USERNAME:HASH__*
api.php?action=__getPosts__&hash=*__API_KEY__*
</pre>

*<a name="getPosts-examples" href="#getPosts-examples">Examples</a>:*
<pre>api.php?action=__getPosts__&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getPosts__&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
</pre>

*<a name="getPosts-response" href="#getPosts-response">Response</a>:*
<pre><code>{
  "count": 2,
  "posts": {
    "1": {
      "post_id": 1,
      "thread_id": 1,
      "user_id": 1,
      "username": "Contex",
      "post_date": 1309113432,
      "message": "Post message",
      "ip_id": 336,
      "message_state": "visible",
      "attach_count": 0,
      "position": 0,
      "likes": 0,
      "like_users": "a:0:{}",
      "warning_id": 0,
      "warning_message": "",
      "node_id": 10,
      "title": "Thead title",
      "absolute_url":"http:\/\/xenapi.net\/index.php?posts\/1\/"
    },
    "2": {
      "post_id": 2,
      "thread_id": 2,
      "user_id": 1,
      "username": "Contex",
      "post_date": 1309113527,
      "message": "Post message",
      "ip_id": 337,
      "message_state": "visible",
      "attach_count": 0,
      "position": 0,
      "likes": 0,
      "like_users": "a:0:{}",
      "warning_id": 0,
      "warning_message": "",
      "node_id": 10,
      "title": "Thead title",
      "absolute_url":"http:\/\/xenapi.net\/index.php?posts\/2\/"
    }
  }
}</code></pre>

***

h4. <a name="getProfilePost" href="#getProfilePost">getProfilePost</a>

Returns any relevant thread information about the specified by the "*__value__*" parameter.

*NOTE:* Only profile post ID's can be used for the "*__value__*" parameter. Profile post ID's can be found by using the '<a href="#getProfilePosts">getProfilePosts</a>' action.

*<a name="getProfilePost-error-codes" href="#getProfilePost-error-codes">Error Codes</a>:*

|_. Error ID |_. Cause of error |
| "*1*":#error-id-1 | The "value" parameter was set but empty |
| "*3*":#error-id-3 | Neither of the "value" and "hash" parameters were set |
| "*19*":#error-id-19 | The "value" profile post could not be found |
| "*20*":#error-id-20 | The "value" profile post was found but the user has no permission to view the profile post |

See "*Error Codes*":#error-codes for more information.

*<a name="getProfilePost-requests" href="#getProfilePost-requests">Requests</a>:*
<pre>api.php?action=__getProfilePost__&value=*__POST_ID__*&hash=*__USERNAME:HASH__*
api.php?action=__getProfilePost__&value=*__POST_ID__*&hash=*__API_KEY__*
</pre>

*<a name="getProfilePost-examples" href="#getProfilePost-examples">Examples</a>:*
<pre>api.php?action=__getProfilePost__&value=*__1337__*&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getProfilePost__&value=*__1337__*&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
</pre>

*<a name="getProfilePost-response" href="#getProfilePost-response">Response</a>:*
<pre><code>{
  "profile_post_id": 1337,
  "profile_user_id": 1,
  "user_id": 1,
  "username": "Contex",
  "post_date": 1362256898,
  "message": "Profile post.",
  "ip_id": 413978,
  "message_state": "visible",
  "attach_count": 0,
  "likes": 3,
  "like_users": "a:3:{i:0;a:2:{s:7:\"user_id\";i:1765;s:8:\"username\";s:9:\"ExampleUser1\";}i:1;a:2:{s:7:\"user_id\";i:3259;s:8:\"username\";s:14:\"ExampleUser2\";}i:2;a:2:{s:7:\"user_id\";i:656;s:8:\"username\";s:12:\"ExampleUser3\";}}",
  "comment_count": 4,
  "first_comment_date": 1362270457,
  "last_comment_date": 1362426388,
  "latest_comment_ids": "13539,13551,13573",
  "warning_id": 0,
  "warning_message": ""
}</code></pre>

***

h4. <a name="getProfilePosts" href="#getProfilePosts">getProfilePosts</a>

Returns a list of profile posts.

*NOTE:* Permissions come into play if you use user hashes for the request, meaning that posts will skipped if the user does not have permissions to view the profile post.
Limit is by default 10, you can change this by using the <a href="#parameter-limit">limit</a> parameter.

*<a name="getProfilePosts-error-codes" href="#getProfilePosts-error-codes">Error Codes</a>:*

|_. Error ID |_. Cause of error |
| "*1*":#error-id-1 | The "author" parameter was set but empty |
| "*1*":#error-id-1 | The "profile" parameter was set but empty |
| "*4*":#error-id-4 | The "author" parameter is not a registered user |
| "*4*":#error-id-4 | The "profile" parameter is not a registered user |

See "*Error Codes*":#error-codes for more information.

*<a name="getProfilePosts-additional-parameters" href="#getProfilePosts-additional-parameters">Additional Parameters</a>:*

<a name="getProfilePosts-parameters-order_by" href="#getProfilePosts-parameters-order_by">order_by:</a>

Allows to order the response by a specific field.

|_. Parameter Value |_. Summary |
| "*profile_post_id*":#getProfilePosts-parameters-order_by-profile_post_id | <a name="getProfilePosts-parameters-order_by-profile_post_id" />Profile post ID. |
| "*profile_user_id*":#getProfilePosts-parameters-order_by-profile_user_id | <a name="getProfilePosts-parameters-order_by-profile_user_id" />Profile post user ID. |
| "*user_id*":#getProfilePosts-parameters-order_by-user_id | <a name="getProfilePosts-parameters-order_by-user_id" />Profile user ID. |
| "*username*":#getProfilePosts-parameters-order_by-username | <a name="getProfilePosts-parameters-order_by-username" />Profile post username. |
| "*post_date*":#getProfilePosts-parameters-order_by-post_date | <a name="getProfilePosts-parameters-order_by-post_date" />Profile post date. |
| "*attach_count*":#getProfilePosts-parameters-order_by-attach_count | <a name="getProfilePosts-parameters-order_by-attach_count" />Amount of attachements. |
| "*likes*":#getProfilePosts-parameters-order_by-likes | <a name="getProfilePosts-parameters-order_by-likes" />Amount of likes. |
| "*comment_count*":#getProfilePosts-parameters-order_by-comment_count | <a name="getProfilePosts-parameters-order_by-comment_count" />Amount of comments. |
| "*first_comment_date*":#getProfilePosts-parameters-order_by-first_comment_date | <a name="getProfilePosts-parameters-order_by-first_comment_date" />First comment date. |
| "*last_comment_date*":#getProfilePosts-parameters-order_by-last_comment_date | <a name="getProfilePosts-parameters-order_by-last_comment_date" />Last comment date. |

<a name="getProfilePosts-parameters-author" href="#getProfilePosts-parameters-author">author:</a>

Grabs all the profile posts made by a specific user.
Valid values are: usernames, user id's and user emails.

<a name="getProfilePosts-parameters-profile" href="#getProfilePosts-parameters-profile">profile:</a>

Grabs all the profile posts in a user's profile.
Valid values are: usernames, user id's and user emails.

See "*Additional Parameters*":#additional-parameters for more information.

*<a name="getProfilePosts-requests" href="#getProfilePosts-requests">Requests</a>:*
<pre>api.php?action=__getProfilePosts__&hash=*__USERNAME:HASH__*
api.php?action=__getProfilePosts__&hash=*__API_KEY__*
</pre>

*<a name="getProfilePosts-examples" href="#getProfilePosts-examples">Examples</a>:*
<pre>api.php?action=__getProfilePosts__&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getProfilePosts__&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
</pre>

*<a name="getProfilePosts-response" href="#getProfilePosts-response">Response</a>:*
<pre><code>{
  "count": 2,
  "posts": {
    "1": {
      "post_id": 1,
      "thread_id": 1,
      "user_id": 1,
      "username": "Contex",
      "post_date": 1309113432,
      "message": "Post message",
      "ip_id": 336,
      "message_state": "visible",
      "attach_count": 0,
      "position": 0,
      "likes": 0,
      "like_users": "a:0:{}",
      "warning_id": 0,
      "warning_message": "",
      "node_id": 10,
      "title": "Thead title"
    },
    "2": {
      "post_id": 2,
      "thread_id": 2,
      "user_id": 1,
      "username": "Contex",
      "post_date": 1309113527,
      "message": "Post message",
      "ip_id": 337,
      "message_state": "visible",
      "attach_count": 0,
      "position": 0,
      "likes": 0,
      "like_users": "a:0:{}",
      "warning_id": 0,
      "warning_message": "",
      "node_id": 10,
      "title": "Thead title"
    }
  }
}</code></pre>

***

h4. <a name="getResource" href="#getResource">getResource</a>

Returns any relevant resource information about the specified by the "*__value__*" parameter.

*NOTE:* Only resource ID's can be used for the "*__value__*" parameter. Resource ID's can be found by using the '<a href="#getResources">getResources</a>' action.

*<a name="getResource-error-codes" href="#getResource-error-codes">Error Codes</a>:*

|_. Error ID |_. Cause of error |
| "*1*":#error-id-1 | The "value" parameter was set but empty |
| "*3*":#error-id-3 | Neither of the "value" and "hash" parameters were set |
| "*4*":#error-id-16 | Resource manager was not found |

See "*Error Codes*":#error-codes for more information.

*<a name="getResource-additional-parameters" href="#getResource-additional-parameters">Additional Parameters</a>:*

|_. Parameter Value |_. Description |_. Example |
| "*grab_description*":#getResource-parameters-grab_description | <a name="getResource-parameters-grab_description" />Grab resources with the description of the resource. | NONE |

*<a name="getResource-requests" href="#getResource-requests">Requests</a>:*
<pre>api.php?action=__getResource__&value=*__RESOURCE_ID__*&hash=*__USERNAME:HASH__*
api.php?action=__getResource__&value=*__RESOURCE_ID__*&hash=*__API_KEY__*
</pre>

*<a name="getResource-examples" href="#getResource-examples">Examples</a>:*
<pre>api.php?action=__getResource__&value=*__2__*&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getResource__&value=*__2__*&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
</pre>

*<a name="getResource-response" href="#getResource-response">Response</a>:*
<pre><code>{
  "id": 2,
  "title": "ExampleResource",
  "author_id": 1,
  "author_username": "Contex",
  "state": "visible",
  "creation_date": 1364352654,
  "category_id": 3,
  "version_id": 2,
  "version_string": "1.2.3",
  "file_hash": "6e2702efb9d7b34a48024939f015b5f6",
  "description_id": 2,
  "thread_id": 4601,
  "external_url": "",
  "price": "0.00",
  "currency": "",
  "times_downloaded": 804,
  "times_rated": 1,
  "rating_sum": 5,
  "rating_avg": 5,
  "rating_weighted": 3.1818182468414,
  "times_updated": 0,
  "times_reviewed": 1,
  "last_update": 1364352654
}</code></pre>

***

h4. <a name="getResources" href="#getResources">getResources</a>

Returns all the resources in the resource manager, if author is not specified, default (all) is used instead.

*<a name="getResources-error-codes" href="#getResources-error-codes">Error Codes</a>:*

|_. Error ID |_. Cause of error |
| "*1*":#error-id-1 | The "author" parameter was set but empty |
| "*3*":#error-id-14 | The "hash" parameter did not have any resources |
| "*4*":#error-id-16 | Resource manager was not found |

See "*Error Codes*":#error-codes for more information.

*<a name="getResources-additional-parameters" href="#getResources-additional-parameters">Additional Parameters</a>:*

|_. Parameter Value |_. Description |_. Example |
| "*grab_description*":#getResource-parameters-grab_description | <a name="getResources-parameters-grab_description" />Grab resources with the description of the resource. | NONE |
| "*category_id*":#getResources-parameters-category_id | <a name="getResources-parameters-category_id" />Grab resources from a specific category ID. | 1 |

*<a name="getResources-requests" href="#getResources-requests">Requests</a>:*
<pre>api.php?action=__getResources__&hash=*__USERNAME:HASH__*
api.php?action=__getResources__&hash=*__API_KEY__*
api.php?action=__getResources__&author=*__AUTHOR__*&hash=*__USERNAME:HASH__*
api.php?action=__getResources__&author=*__AUTHOR__*&hash=*__API_KEY__*
api.php?action=__getResources__&author=*__AUTHOR__*&hash=*__API_KEY__*&category_id=*__CATEGORY_ID__*&grab_description
api.php?action=__getResources__&author=*__AUTHOR__*&hash=*__API_KEY__*&grab_description
</pre>

*<a name="getResources-examples" href="#getResources-examples">Examples</a>:*
<pre>api.php?action=__getResources__&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getResources__&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
api.php?action=__getResources__&author=*__Contex__*&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getResources__&author=*__Contex__*&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
api.php?action=__getResources__&author=*__Contex__*&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*&category_id=*__1__*&grab_description
api.php?action=__getResources__&author=*__Contex__*&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*&grab_description
</pre>

*<a name="getResources-response" href="#getResources-response">Response</a>:*
<pre><code>{
  "total": 2,
  "resources": [
    {
      "id": 2,
      "title": "ExampleResource",
      "author_id": 1,
      "author_username": "Contex",
      "state": "visible",
      "creation_date": 1364352654,
      "category_id": 3,
      "version_id": 2,
      "version_string": "1.2.3",
      "file_hash": "6e2702efb9d7b34a48024939f015b5f6",
      "description_id": 2,
      "thread_id": 4601,
      "external_url": "",
      "price": "0.00",
      "currency": "",
      "times_downloaded": 804,
      "times_rated": 1,
      "rating_sum": 5,
      "rating_avg": 5,
      "rating_weighted": 3.1818182468414,
      "times_updated": 0,
      "times_reviewed": 1,
      "last_update": 1364352654
    },
    {
      "id": 5,
      "title": "ExampleResource2",
      "author_id": 2,
      "author_username": "ExampleUser",
      "state": "visible",
      "creation_date": 1364359662,
      "category_id": 2,
      "version_id": 5,
      "version_string": "1.5.3",
      "file_hash": "6e2702efb9d7b34a48024939f015b5f6",
      "description_id": 5,
      "thread_id": 2449,
      "external_url": "",
      "price": "0.00",
      "currency": "",
      "times_downloaded": 54,
      "times_rated": 4,
      "rating_sum": 20,
      "rating_avg": 5,
      "rating_weighted": 3.5714285373688,
      "times_updated": 0,
      "times_reviewed": 3,
      "last_update": 1364359662
    }
  ]
}</code></pre>

***

h4. <a name="getStats" href="#getStats">getStats</a>

Returns a list of general stats items.

*NOTE:* If user hash is used, some data may be ignored unless the user can bypass user privacy.

*<a name="getStats-additional-parameters" href="#getStats-additional-parameters">Additional Parameters</a>:*

|_. Parameter Value |_. Description |_. Example |
| "*include_deleted*":#getStats-parameters-include_deleted | <a name="getStats-parameters-include_deleted" />Include the deleted threads/posts in the stats. | NONE |

*<a name="getStats-requests" href="#getStats-requests">Requests</a>:*
<pre>api.php?action=__getStats__&hash=*__USERNAME:HASH__*
api.php?action=__getStats__&hash=*__API_KEY__*
api.php?action=__getStats__&hash=*__API_KEY__*&include_deleted
</pre>

*<a name="getStats-examples" href="#getStats-examples">Examples</a>:*
<pre>api.php?action=__getStats__&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getStats__&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
api.php?action=__getStats__&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*&include_deleted
</pre>
*<a name="getStats-response" href="#getStats-response">Response</a>:*
<pre><code>{
  "threads": 1822,
  "posts": 350388,
  "conversations": 4541,
  "conversations_messages": 106495,
  "members": 7939,
  "latest_member": {
    "user_id": 7950,
    "username": "Example User"
  },
  "registrations_today": 5,
  "threads_today": 1,
  "posts_today": 549,
  "users_online": 57
}</code></pre>

***

h4. <a name="getThread" href="#getThread">getThread</a>

Returns any relevant thread information about the specified by the "*__value__*" parameter.

*NOTE:* Only thread ID's can be used for the "*__value__*" parameter. Thread ID's can be found by using the '<a href="#getThreads">getThreads</a>' action.

*<a name="getThread-error-codes" href="#getThread-error-codes">Error Codes</a>:*

|_. Error ID |_. Cause of error |
| "*1*":#error-id-1 | The "value" parameter was set but empty |
| "*3*":#error-id-3 | Neither of the "value" and "hash" parameters were set |
| "*19*":#error-id-19 | The "value" thread could not be found |
| "*20*":#error-id-20 | The "value" thread was found but the user has no permission to view the thread |

See "*Error Codes*":#error-codes for more information.

*<a name="getThread-requests" href="#getThread-requests">Requests</a>:*
<pre>api.php?action=__getThread__&value=*__THREAD_ID__*&hash=*__USERNAME:HASH__*
api.php?action=__getThread__&value=*__THREAD_ID__*&hash=*__API_KEY__*
</pre>

*<a name="getThread-examples" href="#getThread-examples">Examples</a>:*
<pre>api.php?action=__getThread__&value=*__1337__*&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getThread__&value=*__1337__*&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
</pre>

*<a name="getThread-response" href="#getThread-response">Response</a>:*
<pre><code>{
  "thread_id": 1337,
  "node_id": 49,
  "title": "Example Title!",
  "reply_count": 30,
  "view_count": 5552,
  "user_id": 1,
  "username": "Contex",
  "post_date": 1364753569,
  "sticky": 1,
  "discussion_state": "visible",
  "discussion_open": 1,
  "discussion_type": "",
  "first_post_id": 311155,
  "first_post_likes": 3,
  "last_post_date": 1367780682,
  "last_post_id": 347382,
  "last_post_user_id": 2,
  "last_post_username": "ContextTest",
  "prefix_id": 0,
  "absolute_url":"http:\/\/xenapi.net\/index.php?thread\/1337\/"
}</code></pre>

***

h4. <a name="getThreads" href="#getThreads">getThreads</a>

Returns a list of threads.

*NOTE:* Permissions come into play if you use user hashes for the request, meaning that threads will skipped if the user does not have permissions to view the thread.
Limit is by default 10, you can change this by using the <a href="#parameter-limit">limit</a> parameter.

*<a name="getThreads-error-codes" href="#getThreads-error-codes">Error Codes</a>:*

|_. Error ID |_. Cause of error |
| "*1*":#error-id-1 | The "author" parameter was set but empty |
| "*1*":#error-id-1 | The "node_id" parameter was set but empty |
| "*4*":#error-id-4 | The "author" parameter is not a registered user |
| "*4*":#error-id-4 | Could not find any nodes with the "node_id" parameter |
| "*21*":#error-id-21 | The "node_id" parameter was not a number |

See "*Error Codes*":#error-codes for more information.

*<a name="getThreads-additional-parameters" href="#getThreads-additional-parameters">Additional Parameters</a>:*

<a name="getThreads-parameters-order_by" href="#getThreads-parameters-order_by">order_by:</a>

Allows to order the response by a specific field.

|_. Parameter Value |_. Summary |
| "*title*":#getThreads-parameters-order_by-title | <a name="getUsers-parameters-order_by-title" />Thread title. |
| "*post_date*":#getThreads-parameters-order_by-post_date | <a name="getThreads-parameters-order_by-post_date" />Post date. |
| "*view_count*":#getThreads-parameters-order_by-view_count | <a name="getThreads-parameters-order_by-view_count" />Amount of views. |
| "*reply_count*":#getThreads-parameters-order_by-reply_count |  <a name="getThreads-parameters-order_by-reply_count" />Amount of replies. |
| "*first_post_likes*":#getThreads-parameters-order_by-first_post_likes |  <a name="getThreads-parameters-order_by-first_post_likes" />Amount of likes in the first post. |
| "*last_post_date*":#getThreads-parameters-order_by-last_post_date |  <a name="getThreads-parameters-order_by-last_post_date" />Last post date. |
<a name="getThreads-parameters-author" href="#getThreads-parameters-author">author:</a>

Grabs all the threads made by a specific user.
Valid values are: usernames, user id's and user emails.

<a name="getThreads-parameters-node_id" href="#getThreads-parameters-node_id">node_id:</a>

Grabs all the threads by a specific node ID.
Valid value is only a node ID.

See "*Additional Parameters*":#additional-parameters for more information.

*<a name="getThreads-requests" href="#getThreads-requests">Requests</a>:*
<pre>api.php?action=__getThreads__&hash=*__USERNAME:HASH__*
api.php?action=__getThreads__&hash=*__API_KEY__*
</pre>

*<a name="getThreads-examples" href="#getThreads-examples">Examples</a>:*
<pre>api.php?action=__getThreads__&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getThreads__&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
</pre>

*<a name="getThreads-response" href="#getThreads-response">Response</a>:*
<pre><code>{
  "count": 2,
  "threads": {
    "1": {
      "thread_id": 1,
      "node_id": 10,
      "title": "Example Title 1",
      "reply_count": 0,
      "view_count": 916,
      "user_id": 2,
      "username": "Contex",
      "post_date": 1309113432,
      "sticky": 0,
      "discussion_state": "visible",
      "discussion_open": 1,
      "discussion_type": "",
      "first_post_id": 1,
      "first_post_likes": 0,
      "last_post_date": 1309113432,
      "last_post_id": 1,
      "last_post_user_id": 2,
      "last_post_username": "ExampleUser",
      "prefix_id": 0,
      "absolute_url":"http:\/\/xenapi.net\/index.php?thread\/1\/"
    },
    "2": {
      "thread_id": 2,
      "node_id": 10,
      "title": "Example Title 2",
      "reply_count": 0,
      "view_count": 349,
      "user_id": 2,
      "username": "Contex",
      "post_date": 1309113527,
      "sticky": 0,
      "discussion_state": "visible",
      "discussion_open": 1,
      "discussion_type": "",
      "first_post_id": 2,
      "first_post_likes": 0,
      "last_post_date": 1309113527,
      "last_post_id": 2,
      "last_post_user_id": 2,
      "last_post_username": "ExampleUser",
      "prefix_id": 0,
      "absolute_url":"http:\/\/xenapi.net\/index.php?thread\/2\/"
    }
  }
}</code></pre>

***

h4. <a name="getUser" href="#getUser">getUser</a>

Returns any relevant user information about the specified by the "*__value__*" parameter.

*NOTE:* Only usernames, user ID's and e-mails can be used for the "*__value__*" parameter. 
The result varies on the user's permission level, using an API key bypasses the permission checks.

*<a name="getUser-error-codes" href="#getUser-error-codes">Error Codes</a>:*

|_. Error ID |_. Cause of error |
| "*1*":#error-id-1 | The "value" parameter was set but empty |
| "*3*":#error-id-3 | Neither of the "value" and "hash" parameters were set |
| "*4*":#error-id-4 | The "value" parameter is not a registered user |

See "*Error Codes*":#error-codes for more information.

*<a name="getUser-requests" href="#getUser-requests">Requests</a>:*
<pre>api.php?action=__getUser__&hash=*__USERNAME:HASH__*
api.php?action=__getUser__&value=*__OTHER_USERNAME__*&hash=*__USERNAME:HASH__*
api.php?action=__getUser__&value=*__OTHER_USERNAME__*&hash=*__API_KEY__*
api.php?action=__getUser__&value=*__EMAIL__*&hash=*__USERNAME:HASH__*
api.php?action=__getUser__&value=*__EMAIL__*&hash=*__API_KEY__*
api.php?action=__getUser__&value=*__USER_ID__*&hash=*__USERNAME:HASH__*
api.php?action=__getUser__&value=*__USER_ID__*&hash=*__API_KEY__*
</pre>

*<a name="getUser-examples" href="#getUser-examples">Examples</a>:*
<pre>api.php?action=__getUser__&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getUser__&value=*__JohnDoe__*&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getUser__&value=*__JohnDoe__*&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
api.php?action=__getUser__&value=*__contex@xenapi.net__*&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getUser__&value=*__contex@xenapi.net__*&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
api.php?action=__getUser__&value=*__1__*&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getUser__&value=*__1__*&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
</pre>

*<a name="getUser-response" href="#getUser-response">Response</a>:*
<pre><code>{
  "user_id": 1,
  "username": "Contex",
  "email": "contex@xenapi.net",
  "gender": "",
  "custom_title": "",
  "language_id": 1,
  "style_id": 5,
  "timezone": "Europe\/Amsterdam",
  "visible": 1,
  "user_group_id": 3,
  "secondary_group_ids": "2,7",
  "display_style_group_id": 3,
  "permission_combination_id": 63,
  "message_count": 591,
  "conversations_unread": 10,
  "register_date": 1333977020,
  "last_activity": 1366660270,
  "trophy_points": 63,
  "alerts_unread": 4,
  "avatar_date": 1363566951,
  "avatar_width": 192,
  "avatar_height": 192,
  "gravatar": "",
  "user_state": "valid",
  "is_moderator": 1,
  "is_admin": 1,
  "is_banned": 0,
  "like_count": 146,
  "warning_points": 0,
  "mood_id": 20,
  "friend_count": 1,
  "personal_friend_count": 0
}</code></pre>

***

h4. <a name="getUsers" href="#getUsers">getUsers</a>

Returns any relevant user information about the specified by the "*__value__*" parameter.

*NOTE:* Only usernames can be used for the "*__value__*" parameter. 
Asterisk (*) can be used as a wildcard.

*<a name="getUsers-error-codes" href="#getUsers-error-codes">Error Codes</a>:*

|_. Error ID |_. Cause of error |
| "*1*":#error-id-1 | The "value" parameter was set but empty |
| "*3*":#error-id-3 | Neither of the "value" and "hash" parameters were set |
| "*4*":#error-id-4 | The "value" parameter is not a registered user |

See "*Error Codes*":#error-codes for more information.

*<a name="getUsers-additional-parameters" href="#getUsers-additional-parameters">Additional Parameters</a>:*

<a name="getUsers-parameters-order_by" href="#getUsers-parameters-order_by">order_by:</a>

Allows to order the response by a specific field.

|_. Parameter Value |_. Summary |
| "*user_id*":#getUsers-parameters-order_by-user_id | <a name="getUsers-parameters-order_by-user_id" />The ID of the user. |
| "*message_count*":#getUsers-parameters-order_by-message_count | <a name="getUsers-parameters-order_by-message_count" />Amount of posts/messagse. |
| "*conversations_unread*":#getUsers-parameters-order_by-conversations_unread | <a name="getUsers-parameters-order_by-conversations_unread" />Amount of unread conversations. |
| "*register_date*":#getUsers-parameters-order_by-register_date |  <a name="getUsers-parameters-order_by-register_date" />Registration date. |
| "*last_activity*":#getUsers-parameters-order_by-last_activity |  <a name="getUsers-parameters-order_by-last_activity" />Last activity date. |
| "*trophy_points*":#getUsers-parameters-order_by-trophy_points |  <a name="getUsers-parameters-order_by-trophy_points" />Amount of trophy points. |
| "*alerts_unread*":#getUsers-parameters-order_by-alerts_unread | <a name="getUsers-parameters-order_by-alerts_unread" />Amount of unread alerts. |
| "*like_count*":#getUsers-parameters-order_by-like_count | <a name="getUsers-parameters-order_by-like_count" />Amount of likes. |

See "*Additional Parameters*":#additional-parameters for more information.

*<a name="getUsers-requests" href="#getUsers-requests">Requests</a>:*
<pre>api.php?action=__getUsers__&value=__USERNAME__&hash=*__USERNAME:HASH__*
api.php?action=__getUsers__&value=__USERNAME__&hash=*__API_KEY__*
api.php?action=__getUsers__&value=__USERN*__&hash=*__USERNAME:HASH__*
api.php?action=__getUsers__&value=__USERN*__&hash=*__API_KEY__*
api.php?action=__getUsers__&value=__U*__&hash=*__USERNAME:HASH__*
api.php?action=__getUsers__&value=__U*__&hash=*__API_KEY__*
</pre>

*<a name="getUsers-examples" href="#getUsers-examples">Examples</a>:*
<pre>api.php?action=__getUsers__&value=__Contex__&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getUsers__&value=__Contex__&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
api.php?action=__getUsers__&value=__Cont*__&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getUsers__&value=__Cont*__&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
api.php?action=__getUsers__&value=__C*__&hash=*__Contex:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08__*
api.php?action=__getUsers__&value=__C*__&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*
</pre>

*<a name="getUsers-response" href="#getUsers-response">Response</a>:*
<pre><code>[
  {
    "user_id": 1,
    "username": "Contex"
  },
  {
    "user_id": 2,
    "username": "ExampleUser"
  }
]</code></pre>

***

h4. <a name="register" href="#register">register</a>

Registers the user with the XenForo installation.

*NOTE:* Make sure this request is sent over a secure connection as you don't want a MIM attack of the password (password is sent in plain text).
This action also only works with an API key, any attempt on using this action without an API key will result in "*error id #10*":#error-id-10 being thrown.

*<a name="register-error-codes" href="#register-error-codes">Error Codes</a>:*

|_. Error ID |_. Cause of error |
| "*1*":#error-id-1 | The "username" parameter was set but empty |
| "*1*":#error-id-1 | The "password" parameter was set but empty |
| "*1*":#error-id-1 | The "email" parameter was set but empty |
| "*1*":#error-id-1 | The "x" parameter was set but empty |
| "*1*":#error-id-1 | The "language_id" parameter was set but empty |
| "*3*":#error-id-3 | The "username" parameter was not set |
| "*3*":#error-id-3 | The "password" parameter was not set |
| "*3*":#error-id-3 | The "email" parameter was not set |
| "*7*":#error-id-7 | The registration failed, see "*user error codes*":#user-error-codes for more information |
| "*10*":#error-id-10 | API key was not used |

See "*Error Codes*":#error-codes for more information.

See "*User Error Codes*":#user-error-codes for more information regarding registration related errors.

*<a name="register-required-parameters" href="#register-required-parameters">Required Parameters</a>:*

|_. Parameter Value |_. Description |_. Example |
| "*username*":#register-parameters-username| <a name="register-parameters-username" /> Username |  |
| "*password*":#register-parameters-password| <a name="register-parameters-password" /> Password| |
| "*email*":#register-parameters-email| <a name="register-parameters-email" /> Email | |

*<a name="register-additional-parameters" href="#register-additional-parameters">Additional Parameters</a>:*

|_. Parameter Value |_. Description |_. Example |
| "*group*":#register-parameters-group | <a name="register-parameters-group" />The group. | Registered |
| "*gender*":#register-parameters-gender | <a name="register-parameters-gender" />The gender. | male |
| "*custom_title*":#register-parameters-custom_title | <a name="register-parameters-custom_title" />The custom title. | The Owner |
| "*style_id*":#register-parameters-style_id | <a name="register-parameters-style_id" />The style ID. | 1 |
| "*timezone*":#register-parameters-timezone | <a name="register-parameters-timezone" />The timezone. | Europe\Berlin |
| "*visible*":#register-parameters-visible | <a name="register-parameters-visible" />If user is visible or not. | 1 |
| "*dob_day*":#register-parameters-dob_day | <a name="register-parameters-dob_day" />The date of birth day. | 27 |
| "*dob_month*":#register-parameters-dob_month | <a name="register-parameters-dob_month" />The date of birth month. | 12 |
| "*dob_year*":#register-parameters-dob_year | <a name="register-parameters-dob_year" />The date of birth year. | 1980 |
| "*user_state*":#register-parameters-user_state | <a name="register-parameters-user_state" />The user state. | valid |
| "*custom_fields*":#register-parameters-custom_fields | <a name="register-parameters-custom_fields" />The custom field(s) and value. | custom_field_1=custom_value_1,custom_field_2=custom_value_2 |
| "*ip_address*":#register-parameters-ip_address | <a name="register-parameters-ip_address" />The IP of the user. | 127.0.0.1 |
| "*add_groups*":#register-parameters-add_groups | <a name="register-parameters-add_groups" />Add the user to secondary group(s). | 5,6,9 |

<a name="register-parameters-group-info" href="#register-parameters-group-info">group:</a>

Allows to change the group of the user upon registration, make sure that the group exists as it will result in  "*user error id #2*":#user-error-id-2 if not.
Please also note that values that are allowed for the "*__group__*" parameter are the same as the values for the "*getGroup*":#getGroup action.

<a name="register-parameters-user_state" href="#register-parameters-user_state">user_state:</a>

Allows to change the state of the user upon registration, note that if the "*__user_state__*" is not set, the default will be used (depending on your options).
The following options are:
* *email_confirm*: Require an email confirmation for the account to become valid.
* *moderated*: The account is moderated, and has limited access.
* *valid*: The account is valid and does not require any confirmation to be used.

<a name="register-parameters-custom_fields-info" href="#register-parameters-custom_fields-info">custom_fields:</a>

The custom fields format has to follow this format: custom_fields=custom_field1=custom_value1,custom_field2=custom_value2.
"*User error id #5*":#user-error-id-5 will be thrown if the format is wrong.

<a name="register-parameters-group-add_groups" href="#register-parameters-add_groups-info">add_groups:</a>

Allows to add additiona secondary groups user upon registration, make sure that the group exists as it will result in  "*user error id #2*":#user-error-id-2 if not.
Please also note that values that are allowed for the "*__group__*" parameter are the same as the values for the "*getGroup*":#getGroup action.
The groups has to be seperated by a comma, like so: 5,6,9

See "*Additional Parameters*":#additional-parameters for more information.

*<a name="register-requests" href="#register-requests">Requests</a>:*
<pre>api.php?action=register&hash=*__API_KEY__*&username=*__USERNAME__*&password=*__PASSWORD__*&email=*__EMAIL__*
api.php?action=register&hash=*__API_KEY__*&username=*__USERNAME__*&password=*__PASSWORD__*&email=*__EMAIL__*&timezone=*__TIME_ZONE__*&gender=*__GENDER__*&dob_day=*__DOB_DAY__*&dob_month=*__DOB_MONTH__*&dob_year=*__DOB_MONTH__*&ip_address=*__IP_ADDRESS__*
api.php?action=register&hash=*__API_KEY__*&username=*__USERNAME__*&password=*__PASSWORD__*&email=*__EMAIL__*&timezone=*__TIME_ZONE__*&gender=*__GENDER__*&dob_day=*__DOB_DAY__*&dob_month=*__DOB_MONTH__*&dob_year=*__DOB_MONTH__*&ip_address=*__IP_ADDRESS__*&group*=__GROUP__*&language_id=*__LANGUAGE_ID__*&user_state=*__USER_STATE__*</pre>

*<a name="register-examples" href="#register-examples">Examples</a>:*
<pre>api.php?action=register&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*&username=*__Contex__*&password=*__My_Password__*&email=*__me@contex.me__*
api.php?action=register&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*&username=*__Contex__*&password=*__My_Password__*&email=*__me@contex.me__*&timezone=*__Europe/Berlin__*&gender=*__male__*&dob_day=*__27__*&dob_month=*__12__*&dob_year=*__1980__*&ip_address=*__172.16.254.1__*
api.php?action=register&hash=*__d8e8fca2dc0f896fd7cb4cb0031ba249__*&username=*__Contex__*&password=*__My_Password__*&email=*__me@contex.me__*&timezone=*__Europe/Berlin__*&gender=*__male__*&dob_day=*__27__*&dob_month=*__12__*&dob_year=*__1980__*&ip_address=*__172.16.254.1__*&group=*__Registered__*&language_id=*__1__*&user_state=*__valid__*</pre>

*<a name="register-response" href="#register-response">Response</a>:*
<pre><code>{
  "visible": 1,
  "user_group_id": 2,
  "user_state": "valid",
  "language_id": 1,
  "username": "Contex",
  "email": "me@contex.me",
  "timezone": "Europe\/Berlin",
  "gender": "male",
  "style_id": 0,
  "secondary_group_ids": "",
  "display_style_group_id": 2,
  "permission_combination_id": 2,
  "message_count": 0,
  "alerts_unread": 0,
  "conversations_unread": 0,
  "register_date": 1368197942,
  "last_activity": 1368197942,
  "trophy_points": 0,
  "avatar_date": 0,
  "avatar_width": 0,
  "avatar_height": 0,
  "gravatar": "",
  "is_moderator": 0,
  "is_admin": 0,
  "is_banned": 0,
  "like_count": 0,
  "custom_title": "",
  "warning_points": 0,
  "user_id": 5,
  "dob_day": 27,
  "dob_month": 12,
  "dob_year": 1980,
  "csrf_token": "f5c36cd98569ae380b4c0383d8310954514ac64b",
  "status": "",
  "status_date": 0,
  "status_profile_post_id": 0,
  "signature": "",
  "homepage": "",
  "location": "",
  "occupation": "",
  "following": "",
  "ignored": "",
  "avatar_crop_x": 0,
  "avatar_crop_y": 0,
  "about": "",
  "facebook_auth_id": 0,
  "custom_fields": "",
  "content_show_signature": 1,
  "show_dob_date": 1,
  "show_dob_year": 1,
  "receive_admin_email": 1,
  "email_on_conversation": 1,
  "default_watch_state": "watch_email",
  "is_discouraged": 0,
  "alert_optout": "",
  "enable_rte": 1,
  "allow_view_profile": "everyone",
  "allow_post_profile": "members",
  "allow_receive_news_feed": "everyone",
  "allow_send_personal_conversation": "members",
  "allow_view_identities": "everyone",
  "scheme_class": "XenForo_Authentication_Core",
  "data": "a:3:{s:4:\"hash\";s:64:\"f1a9f22e79366a9d7b8fcf18178d7bc95c8057ec6f8904b48809f24c2f40efdb\";s:4:\"salt\";s:64:\"f30d7f122f8db2f2c9f92755a667149ed524ae50ab1c0e2f269c4588f8e5835a\";s:8:\"hashFunc\";s:6:\"sha256\";}",
  "remember_key": "11d20c2e9ffbbd7466a872dacf18051a47d94dce"
}</code></pre>

***

h4. <a name="createPost" href="#createPost">createPost</a>

Creates a new post as the specified user 

See "*Error Codes*":#error-codes for more information.

See "*User Error Codes*":#user-error-codes for more information regarding registration related errors.

*<a name="createPost-required-parameters" href="#createPost-required-parameters">Required Parameters:</a>:*

|_. Parameter Value |_. Description |_. Example |
| "*grab_as*":#createPost-parameters-grab_as| <a name="createPost-parameters-grab_as" /> Post author | |
| "*thread_id*":#createPost-parameters-thread_id| <a name="createPost-parameters-thread_id" /> Thread Id | |
| "*message*":#createPost-parameters-message| <a name="createPost-parameters-message" /> Message | Lorem [b]ipsum[/b] |

***
