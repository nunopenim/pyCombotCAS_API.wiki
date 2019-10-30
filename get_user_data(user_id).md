This function takes a user_id, with int type (although string might work too, it is casted
to string anyway). It parses that user_id and requests to the CAS_QUERY_URL the info about
it. It will then parse the json file and return the userdata as a dictionary. To access the
fields, you do like a normal Python dict. It can be used directly as a function, although
in a normal application it is irrelevant.