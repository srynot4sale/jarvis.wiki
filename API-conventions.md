The API is designed to be as flexible as possible, and allow for adding extra functionality on the server and have the clients immediately reflect this without the need for modification.

## Calls ##
The API handler is invoked when a request is sent to the HTTP server in the `/api/` namespace. All API calls are currently GET requests. This isn't ideal (it would be great to use the other REST verbs) however it is the more flexible option when you consider future interfaces (voice, cli, natural language).

URIs are routed by the following convention:
```
/api/$function/$action/$data
```


* `$function` - this maps to modules in the functions/ source directory, which are registered with the kernel on startup
* `$action` - this maps to python classes in modules. They are named `action_$action` and extend `kernel.action.action`. The API calls their execute() methods
* `$data` - this is free-form data from the URI that is passed to the action's execute() method as a parameter


## Responses ##
Responses are sent by returning an instance of the `function.reponse` class from the execute method called.
Responses are sent to the client as a the JSON equivelant of the response class's properties.

These are it's properties:

* `state` - The status of the response, also indicated by the HTTP response code. One of the `function.STATE_*` constants, indicating success or the type of failure
* `message` - Either the entirety of the response, or information about the data supplied
* `data` - An ordered list of data (can be empty), explained below
* `write` (default 0) - 0/1. 1 indicates that the response changed data and shouldn't be cached, etc (treat the response as you would the response of a POST request)
* `actions` - A dict of actions that are related to this API call (can be empty), explained below
* `notification` (optional) - A notification about an action that was just performed
* `redirected` (optional) - The response's API call (if it differs from the API call originally made by the client)


### States ###
The available response states are currently as follows (see `functions/function.py`):
* `STATE_SUCCESS (200)` - used for successful requests. Also used when responses are empty
* `STATE_FAILURE (400)` - used for user error, e.g. bad input
* `STATE_PANIC (500)` - used for system error, e.g. exceptions
* `STATE_AUTHERR (401)` - used for authentication failures


## Data format ##
The `data` property in an API response has a specific format to make it possible to display many types of information in a client without any need for specific customisations. The data property should be a list, with no keys. Each item in the list corresponds to a printable list item and it's meta data.

**NOTE**: When returning a response that is "empty", the data argument should never include other information. Checking the length of the data list should be sufficient for the client to know whether any data was returned. Please use the actions property for follow up actions.

Each of these list items is also a list, with the following ordered entries:

1. `string` The printable list item
2. `string` (optional) The api call to be made if this item is clicked/pressed. In the API format, not the URI format (e.g. "list view today", mapping by the client to "/api/list/view/today")
3. `list` (optional) List of actions relating to this list item (up to the client on how to display these). See below for format.
4. `object` (optional) Meta data for this list item


## Actions ##
API requests, and also data items can have associated actions. These are returned in the following format:

Actions are returned as a JSON object. The indexes are the displayed action names (a string), and the values are the api call to be made if the action is chosen (a string, API format e.g. `list view today`).

There are some additional conventions around actions:
* If the action name is surrounded in square brakets, it's considered meta-data (e.g. a tag). But it is still expected to have an associated api call.
* If the API call has a % in it, it is considered to be incomplete (see below). The convention is to suffix the action name with a elipses to show that the user will be required to do something before it completes.


## Incomplete API calls ##
Sometimes we'd like some user input in our API calls, but we want to have them to write out the entire API call. To achieve this we use the % character to indicate a "variable". For example:
```
list add today %List_item
```
The above API call should cause the client to display a dialog asking for additional information. For each match of the regex /\%[A-Za-z_]+/ the client should display a textbox awaiting input, and the user's input should replace the match when the API call is submitted. The text following the % is the label for the input (swapping the underscores for spaces).

A default value for each value can be supplied in curly brackets. For example:
```
list update today 1123 %New_description{Old description}
```