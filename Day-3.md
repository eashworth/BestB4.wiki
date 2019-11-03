## Overview

* met with Sophie to check in our ideas and progress report, advised on testing frameworks such as jest and also deployment options such as netlify.
* group mobbing starting project from scratch after spiking.
* using google hangouts to share screen 

FOLLOWING TO BE ADDED TO READ ME:
brew install mongodb/brew/mongodb-community-shell
brew tap mongodb/brew
brew install mongodb-community@4.0
brew services start mongodb-community@4.0

After our first sprint demo, we consider some of the challenges we face with our tech stack.

**Deployment options ** MongoDB may not work with Heroku. Try Cloud foundry, AWS.

**Testing ** Look at Nightwatch, Cyprus, and Jest for unit tests.

We mob the setup of our backend using a spiked version to set the general direction.

Backend Setup
Downloaded Insomnia API tester.
npm init to create package.json
npm install express express-validator bcryptjs config gravatar jsonwebtoken mongoose request
npm install is the equivalent of bundle - use it when you pull down a repo and need to install the dependencies locally.
npm install -D nodemon concurrently
nodemon auto-refreshes the server when it detects changes in the code.
concurrently allows us to run two servers at the time.
Create a simple webserver In root directory, create a file called server.js const express = require('express'); const app = express(); const PORT = process.env.PORT|| 5000 app.listen(PORT, () => console.log('Server has started)); Create your first endpoint (route) - req and res are request and response: app.get(‘/‘, (req, res) => res.send(“Hello”)); The line above will return hello when a get request is made to the API. In package.json

Add:

"scripts": { "start": "node server", "server": "nodemon" }

npm run server => error The server was initialised as index.js, so it doesn't match with the name of server.js To fix, rename server.js to index.js Server has now started.

Back end test Go into insomnia and type in the GET field: http://localhost:5000 => see Hello in insomnia response field. Download Mongo, install locally and test we can connect our server to our database: $brew tap mongodb/brew $brew install mongodb-community@4.0 $brew services start mongodb-community@4.0 $mongo => MongoDB shell version v4.2.0 etc etc etc - i.e. mongo is now installed. ctrl+C $npm run server => Server has started We have connected

So we have connected our server to our database.

Create files for routes Create routes/api/list_of_folders Create three files: auth.js, users.js, posts.js

In each file, add:

const express = require('express'); const router = express.Router(); router.get('/', (req, res) => res.send('Testing')) module.exports = router;

This will allow you to put routes into a separate file from your main index.js.

Now you need to add allow your index.js to access these separate routes. You do this by using the following in index.js:

app.use('api/users', require('/routes/api/users')); app.use('api/auth', require('/routes/api/auth')); app.use('api/posts', require('/routes/api/posts'));

You should now be able to make a request to all of these users.

The alternative to the above approach of creating individual route files is to put all of the routes in your index.js.

route.get is allowing you to use the three files (otherwise you would use app.get).

Test each route in turn by making a GET request in insomnia to the different routes in our localhost API:

http://localhost:5000/api/users http://localhost:5000/api/auth http://localhost:5000/api/posts

Each time, => see "We have connected" in the insomnia response field.

We now create the user model. First, create a new folder and the model inside it

Models/User.js

Within your User.js file you should have the following- const mongoose = require('mongoose'); const UserSchema = new mongoose.Schema({ name: { type: String, required: true } email: { type: String, required: true, unique: true } avatar: { type: String } })

module.exports = User = mongoose.model('user', UserSchema);

You can also add extra data as you see fit.

Check database $mongo $show dbs $use bestB4

Now, we start working on our routes. Firstly, change your get route into a post route - as we’ll be posting data to our API.

In users.js:

router.post('/', (req, res) => { res.send('Test') })

In your index.js:

On this occasion, we’re passing in information to our API. To do this we have to write the following line in your index.js, immediately after the const PORT line:

app.use(express.json( { extended: false })) (This is doing the same as using body-parser: when you make a post request, this allows you to send data).

In users.js:

At this point, we need to handle what happens if the user doesn’t send what we want. We do this through express validator (that we have already downloaded. To start with add the following to the top of your file:

const { check, validationResult } = require('express-validator/check') (It checks that they have sent json. If not, it will be invalid).

Now visit insomnia: http://localhost:5000/api/users

Make a post request:

In the header tab: Content-Type

New value: application/json (This is us letting it know to expect json).

You should see 'Testing login" in the response field.

Validating user input

Then add the following to your route (to check that they have sent name, email and password, before you put their info in the database):

router.post('/', [ check('name', 'Name is required').not().isEmpty(), check('email', 'Please include a valid email').isEmail(), check('password', 'Please enter a password with 6 or more characters').isLength({ min: 6 }) ], async (req, res) => { const errors = validationResult(req); if (!errors.isEmpty()) { return res.status(400).json({ errors: errors.array() }); } res.send(“Body was sent successfully”) })

The second part of the above enters any errors into an array. It then checks whether the array is empty, and returns accordingly.

Now visit insomnia: http://localhost:5000/api/users Make a post: In the Json tab: { "name": "testname" } Then press send.

As you can see, we’ve added a second parameter that checks if everything has been added as it should have been. This returns an array with any potential errors. We can then do as we wish for that array. On this occasion, we’re returning an error message is there’s anything in the array.

Now is a good time to test the route to make sure that you’re getting the error messages that you expected.

Taking the data entered by the user (name, email, password), putting it into a new user object and placing that into the database:

Now that we’ve validated that the information we’re getting back is all there, let’s work on registering the user. The following lines are placed amongst the existing code in users.js, so look at the users.js file to see where these lines go:

To start you have pull in your user model. Add the following at the top users.js:

const User = require('../../models/User');

The first thing you need to do is delete the res.send as we’re doing something different with the data we received After, let’s restructure so we can pull out the relevant parts of the req.body:

const { name, email, password } = req.body req.body is how you access their response (what comes in in the body) The above line takes the name, email and password out of the user object, and parallel-assigns them to the constants name, email and password. We can now access each part of the body without having to call req.body first.

The next thing we have to be aware of is that we’re using a promise - e.g. we need to wait to get information back before we can do something with it. We need to add ‘async’ at the start of our existing function (before (req, res) when it returns a promise: So you end up with:

async (req, res) => {

We then want to create a try/catch in order to deal with any errors that come back. Under the line const { name, email, password } = req.body, add: try{ }catch (err) { } Now we need to try and find the user: let user = await User.findOne({ email: email })

In the above we use await because we’re getting a promise back- the function will not complete until it has returned something.

Within the try, let’s catch the error if the user already exists: if (user) { return res.status(400).json({ errors: [{ msg: 'User already exists' }] }) }

Now we need to bring in our gravatar package: const gravatar = require('gravatar');

Next we need to add in the gravatar to our model: const avatar = gravatar.url(email)

Let’s create our new user: user = new User({ name, email, avatar, password })

If you've signed up with gravatar, it will use your profile pic.

Before saving the user we need to do one more thing, encrypt the password. Firstly bring in the bcrypt package:

const bcrypt = require('bcryptjs');

You encrypt the password using the following code:

const salt = await bcrypt.genSalt(10); In the above we create a salt that is an encrypted password. The number 10 is an instruction to encrypt to level 10. I is the lowest level of encryption. A bigger number is more secure, but it takes longer to encrypt.

user.password = await bcrypt.hash(password, salt);

Now, we add the encrypted password to our user data before we save it.

await user.save();

At this point use Insomnia to check if you’ve saved the user to your database.

Testing that we have successfully entered a new user object in the database:

In insomnia, visit http:localhost:5000/api/users:

post json { name: "testname" email: "email@123.com" password: "whatever" } and check the response field. (If you have entered the user before, you will get the corresponding message warning you it already exists).

In command line: $mongo $show dbs $use bestB4 => switched to bestB4 $db.users,find() => See a user object containing the various attributes. or $show collections => users

Using auth middleware in our routes, to protect them by checking for the jwt token:

"Middleware" mean it has access to both the request and the response.

We now have our jwt token - we now need to send the token back to protect certain routes.

Firstly, create a folder called middleware and a file called auth.js: middleware/auth.js

In your auth.js file:

const jwt = require('jsonwebtoken'); const config = require('config');

module.exports = function (req, res, next) { const token = req.header('x-auth-token');

if(!token) { return res.status(401).json({ msg: 'No token, go away!' }); } try { const decoded = jwt.verify(token, config.get('jwtToken')); req user = decoded.user; next(); } catch (err) { res.status(401).json({ msg: 'Token is not valid'}) } }

A middleware function has access to the request and the response body. Firstly we get the token through or header - that we send with all of our api calls. We put this into our token variable. If there is not a token we return ‘No token, go away!’.

If there is a token we use jwt.verify in order to check that it is valid - it takes in the token and the secret - that we have in our config file. Then we take the request object and assign a value to the user. We will assign it to the decoded value that has user in the payload. Finally, we call next() - you need this in any middleware.

Implement the auth middleware check in a protected route:

In auth.js in middleware:

const auth = require('../../middleware/auth');

We can protect the route by putting auth in any of our functions:

router.get('/', auth, asynch (req, res) => res.send('You have a successful token'))

In route/api/auth.js: Let’s now use the middleware in a useful way-

try { const user = await User.findById(req.user.id).select('-password'); res.json(user) } catch (err) { console.error(err.message) res.status(500).send('Server Error') } });

In insomnia: http:localhost:5000/api/users:

post In json: { "email": "email123@email.com", "name": "myname", "password": "123456" } Send Copy token from response field

Visit http:localhost:5000/api/auth: Content-type auth token Paste token in

We’re now finding the user by the id that we’ve entered through the token. We can do this because we set the request.user to the token. We can use select to send the data without the password. As always, test your routes with Insomnia.