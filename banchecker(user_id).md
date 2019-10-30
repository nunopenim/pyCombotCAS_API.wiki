This function will take the user_id and combine the actions of both previous functions, in order
to get a practical output. Argument is user_id, which by default is an int (string works too),
and it returns a boolean. If True, user is CAS banned. If False, user has no record in Combot
or there has been an error fetching the data.