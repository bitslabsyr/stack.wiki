# DB & Controller

STACK uses two wrappers, DB & Controller, to let users control the tool from the command line. The DB wrapper is used to write and retrieve information from the database, such as information on a project account or a collector. The Controller wrapper is used to start/stop/restart all STACK processes: collection, data processing, and data insertion.

Listed below are the accessible methods. Further down are detailed instructions to using these wrappers to interacting with STACK.

**DB Wrapper Methods**

* *setup()*: Creates a new project account
* *auth()*: Authenticates a project account
* *get_project_list()*: Lists all current projects saved to a server
* *get_collector_ids()*: Lists the names and IDs for each collector for a given project account
* *get_project_detail()*: Returns all information on a current project and the collectors it owns
* *get_collector_detail()*: Returns the detail for a single collector
* *set_collector_detail()*: Creates a new collector for a given project account
* *get_network_detail()*: Returns the detail for a network module for a given account. Not used directly by users

**Controller Methods**

* *start()*: Starts a given process
* *stop()*: Stops a given process
* *restart()*: Restarts a given process



---

## __main__.py

Users should call __main__.py from the main directory to interact with STACK, which in turn will invoke one of the functions above dependent upon the params passed. All calls return a standard JSON response of:

    {'status': 'x', 'message': 'xxxxx'}

WHERE
* status = 1 on success; 0 on failure
* message = ‘success’ or ‘failure'

Additional data may be contained in this JSON response depending on the function, as detailed below.

To invoke a DB wrapper method, the standard syntax is:

     python __main__.py db {db_method} {params}

WHERE
* db_method - from the list of accessible methods above
* params - listed below for each method

Similarly, to invoke a Controller method, the standard syntax is:

      python __main__.py controller {controller_method} {params}

Below we have documented how to call each wrapper method using this syntax.

### DB Methods

**setup()**

Creates the initial config DB and populates with a list of project accounts. Also sets up that project account’s own personal config database. It will return a failed status if duplicate accounts are inputted.

**Params**
* _project_list_: A JSON encoded list of dictionaries (indexed array in a key-value array via PHP conventions)

     [{'project_name': 'billy', 'password': 'test', 'description': 'hi.'}]

**CLI Syntax**

    python __main__.py db setup JSON_ENCODED_LIST

**Response**

    {'status': 0|1, 'message': 'Success'|'Failed', 'created_projects': [{'project_name': 'name', 'project_id': 'id'}], 'failed_projects': [list_of_names]}

## auth()

When given a project_name and password pair, the auth function returns a Mongo id for that user’s document given a successful response.

**Params**
* project_name
* password

**CLI Syntax**

    python __main__.py db auth my_name my_password

**Response**

    {'status': 0|1, 'message': 'Success'|'Failed', 'project_id': mongo_object_id|None}

## get_project_list()

Returns a list of all project accounts listed in the master config DB.

**CLI Syntax**

    python __main__.py db get_project_list

**Response**

    {'status': 0|1, 'message': 'Success'|'Failed', 'project_count': count_value, 'project_list': [list_of_project_docs]}

## get_project_detail()

When given a project_id will return that project’s details, along with all details of any running collection.

**Params**
* project_id

**CLI Syntax**

    python __main__.py db get_project_detail project_id

**Response**

    {
      'status': 1|0,
      'message': 'Success'|'Failed',
      'project_id': id,
      'project_name': name,
      'project_description': description,
      'project_config_db': configdb_name,
      'collectors': [list_of_collector_docs]
    }

## get_collector_detail()

When given a project_id and collector_id, returns the details for that given collector.

**Params**
* project_id
* collector_id

**CLI Syntax**

    python __main__.py db get_collector_detail project_id collector_id

**Response**

    {'status': 0|1, 'message': 'Success'|'Failed', 'collector': {collector_doc_from_mongo}}

## get_network_detail()

When given a project_id and network module name (i.e. ‘twitter’), returns the details for that network’s control module.

**Params**
* project_id
* network

**CLI Syntax**

    python __main__.py db get_network_detail project_id network

**Response**

    {'status': 0|1, 'message': 'Success'|'Failed', 'collector': {network_doc_from_mongo}}

## set_collector_detail()

For a project account, sets up a config doc for the given collector within the user’s config database. Can also be called as an update function. The wrapper checks if the collector exists (based on a unique naming scheme) and will update if it is found in the DB. Also creates an entry in the project account’s ‘project_list’ key in the project document

**Params**
* project_id
* network
* api (i.e. track or follow for Twitter)
* collector_name - user inputted name
* terms_list (array / list format)
* api_credentials_dict - a dictionary of OAuth info, for Twitter:

    {
      'consumer_key': XXXX,
      'consumer_secret': XXXX,
      'access_token': XXXX,
      'access_token_secret': XXXX
    }

**Response**

    {'status': 0|1, 'message': 'Success'|'Failed'}

## set_network_status() & set_collector_status()

These two methods handle flag interaction for STACK scripts and are not called directly as part of the DB wrapper. Instead, these two functions are called by the STACK Controller. In STACK v1.0 all flag interaction has been abstracted away from the front-end.

### Controller Methods
