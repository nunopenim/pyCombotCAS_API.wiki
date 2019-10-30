This function fetches and parses the user_id data to get a time (in Epoch format). As with all the 
other functions, it returns a string, but not before converting it (using Python's datetime library)
in a human readable format. It will then return the time in the format of hh:mm:ss, dd-mm-yyyy. This
time is in UTC format, for international use. If it fails to get a time (because user might not be
CAS banned at all), it returns None.