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

## 1. How to define middleware
Sinatra is defining middleware as a normal class. Also the middleware accepts arguments to be customized. 

We should also define each middleware by a class. To support the arguments the class could be generated with newWith: aDictionary on ClassSide.
It might be helpful to have an abstract class RPMiddleware which sets subclass responsibility.
* class>>newWith:
* class>>argumentNames/keys & dataTypes (to validate argument dictionary)
* 

## 2. How to limit middleware to specific routes
In Sinatra the controller self calls the middleware by the keyword **use**



What has to be thought about:
Order of execution of middleware, if more than one is registered.
Shall we support dependencies between middleware?

