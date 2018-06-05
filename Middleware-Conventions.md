# preHook and postHook
The preHook method of a middleware has to return true if you want to continue the request handling. Otherwise return false what implies that the call chain is aborted and the postHook isn't executed anymore. Additionally there have to be an error handling in the preHook if the middleware chooses to be aborted.

# blacklisting
You can blacklist certain URLS by adding them to the specific middleware you do not want to use with this URL. You have to repeat this for every middleware you do not want to use with specific URLS. Blacklisting supports regex. If a regex machtes with an url true is returned otherwise false.

# globalMiddleware
You can add middleware which is always included in the call chain. Do this by the class method of application.
The method #globalMiddleware returns an OrderedCollection with symbols.

# Example
See testing. There are different Middlewares and Handlers.