#Function executeCheck
Usage: bpOriginCheck.executeCheck(PARAMS)

Parameters:
(1) *homeurl: expected url as STRING - Location of the normal website url. (where the file would normally be located)
(2) *action: expected "redirect" or "message" as STRING - Type of action used when URL's don't match. If chosen message. a simple error message will be
                                                          placed on the website replacing the entire html. (recommended). If youre using redirect you'll
                                                          also need to add the parameter below. This just redirects the user to a specified url.
(3) *if action = "redirect" redirurl: expected url as STRING - ONLY REQUIRED IF ACTION = REDIRECT. Redirect url if Origin Match failed.

Main function. Checks if the site url's match.
Execute once at the start of your script.