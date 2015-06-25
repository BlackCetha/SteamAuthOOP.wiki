####`private __construct()`
- Check if a session is already active, if not start one
- Validate settings or use fallback
- Check if the user returned from steam
   - Validate the users identity
   - Query the Steam Web-API for data about the user
   - Store returned data in a `$_SESSION`-based array
- If the user is logged in, move the data from the `$_SESSION`-array to the class-variables


####`loginUrl()`
- Build the URL of the steam loginscreen

####`goToSteam()`
**Must be called before any text-output. Also, you might want to use `die()` directly after.**
- Redirects the user to the steam loginscreen

####`private static validate()`
- Create a URL to validate the users login against
- Populate POST-query with data and send it

**Returns:** SteamID64 of the user or an empty string on failure

####`logout()`
SteamAuth does not create or destroy your session if youre using one apart from steamauth
- Remove the users data from the `$_SESSION`-cache so the user is logged off from SteamAuth's view
- Redirect to the `logoutpage` if set
