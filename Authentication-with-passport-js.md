### How to create user authentication using Node.js, Express.js, Mongoose.js and Passport.js with simple application example

### modules/packages
```javascript
* passport 
* passport-local
* passport-local-mongoose
* express-session

## express-session
Express-Session is use for storing authentication token in cookies

### initializing passport and express-session

app.use(require('express-session')({
    secret: 'keyboard cat',
    resave: false,
    saveUninitialized: false
}));
app.use(passport.initialize());
app.use(passport.session());

###  passport configuration.

var User = require('./models/user');
passport.use(new LocalStrategy(User.authenticate()));
passport.serializeUser(User.serializeUser());
passport.deserializeUser(User.deserializeUser());

# model

var mongoose = require('mongoose');
var Schema = mongoose.Schema;
var passportLocalMongoose = require('passport-local-mongoose');

var UserSchema = new Schema({
    username: String,
    password: String
});

UserSchema.plugin(passportLocalMongoose);

module.exports = mongoose.model('User', UserSchema);

```