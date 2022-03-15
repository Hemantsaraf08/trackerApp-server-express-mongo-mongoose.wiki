### In express we have a main file (index.js/server.js) and all things are imported there, most of the errors in Express result from imports/requires not being in correct sequence, like app.use(body-parser) is after app.post('/someRoute').

### In express we **exploit req and res obj** meaning that we can attach any data to req obj so as to access that data anywhere in the application. 
Note how we attach user obj to req obj (after successful signin/signup) so that we can use userId anywhere in app (like we did when creating new track)

### middlewares are **function** that have automatic access to req, res, next

### Express gives us a way to modularize code by using express.Route(). 
Ex. const authRoute=express.Route(), and then authRoute.post('/signin'). This is in a way same a app.post('/signin'), but using Route() help us to transfer all code related to '/signin' route to a separate file and use that code by **calling app.use() in index.js** <br/>
If there is a situation where we have a common middleware that is used by all routes of authRoute and we can do authRoute.use(middleWare Name). By doing this we don't have to manually add middleware to each route in authRoute.js file
