# First Ideas about: Support of middleware

Main goal:
make middleware usable in entire RatPack
-> also in auto generated api (models)
The approach is orientating on the middleware concept of Rack which is used by Sinatra. Have a look here: [Sinatra Intro](http://sinatrarb.com/intro#Rack%20Middleware) or [Example Sinatra Middleware](https://medium.com/@igor_marques/writing-a-middleware-for-your-sinatra-app-24982d12f14d)

Questions:
1. How to define middelware
2. How to limit middleware to specific routes
3. How to insert/remove middleware
4. Should we offer a minimal set of standard middleware. If yes which?
5. Order of execution of middleware, if more than one is registered
6. Do we want to support dependencies between middlewares

## 1. How to define middleware
Sinatra is using Rack's middlewares. In Rack, a middleware is a class. It accepts arguments to be customized. See the following example code snippet:

```ruby
# shrimp.rb
class Shrimp
  def initialize(app)
    @app = app       
  end                

  def call(env)      
    @app.call(env)   
  end                
end                  

# config.ru
require 'rack'
require 'rack/lobster'
require 'shrimp'      

use Shrimp            
run Rack::Lobster.new
``` 

env here is information about the environment, in our case, this would be a reference to the threadlocal dictionary - or a status object or something similar, if we want to refactor this dicitonary at some point. Also, we need to pass the next handler to the middleware. In rack, this is stored in the `app` variable passed to the class at instanziation time.

We should also define each middleware as a class. To support the arguments the class could be generated with a class method `newWith: aDictionary`
It might be helpful to have an abstract class RPMiddleware which sets subclass responsibility.
* class>>newWith:
* class>>argumentNames/keys & dataTypes (to validate argument dictionary)

On initialization, the middleware class stores information about what it has to call to propagate the handling of this request to the next middleware or handler. This is passed into newWith.

## 2. How to limit middleware to specific routes
In Sinatra the controller "calls" the middleware with the keyword `use`.

The easiest similar way for Smalltalk would probably be a pragma. We may also want to have a way to use middleware for every handler. In this case, we could add a class method to RPApplication which returns an ordered list which contains all middleware classes that should be applied to every request. This way, you can either apply a middleware to a selected few handlers or to all handlers.


## 3. Inserting and removing middleware
See 2. Middleware can not be modified while the server runs. For edge cases where it's needed, each middleware can be changed to pass on the request without modification, if the user wants this to happen.

## 4. Should we offer a minimal set of standard middleware. If yes which?
possible candidates:

- AuthMiddleware: Having a default middleware for authentication is a nice feature, although implementing it seems rather complex right now since we want to allow human as well as computer access to our handlers and API. These usually do a login on different ways. Humans should be redirected to a login page. Computers should get a http status code which tells them they are missing authentication.
- SessionMiddleware: Allow each handler to store things on server side individually for each client in a session.
- LoggingMiddleware: print a line to the transcript for every incoming request. This seems easy enough to do.

## 5. Order of execution of middleware, if more than one is registered
For the globally used ordered list, the order is clear.
For the pragmas, we guess they have a specified order, so this order should also be clear.

The first middleware is always the first to be called. It has to call the second middleware / the handler, if it decides to not abort request processing. Thus, it's also the last middleware that finishes execution.

The execution order between pragma middleware and the global middleware might be solved with a symbol in the pragma like: #globalMiddleware

``` smalltalk
<middleware: #globalMiddleware ,#MiddlewareClass1, #MiddlewareClass2, #...>
```

If #globalMiddleware not specified then execute global middleware before pragma middleware.

## 6. Do we want to support dependencies between middlewares
In theory, this could happen, eg. a AuthMiddleware could require a SessionMiddleware. The Django Webframework required the user to manually solve these requirements. We couldn't find out any specific way Rack handles dependencies between middlewares.
