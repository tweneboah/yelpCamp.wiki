npm i connect-flash

### Tell express to use flash

1. It require express-session
app.use(require('express-session')({
    secret: 'Am on the way',
    resave:  false,
    saveUninitialized: false
}));


app.use(flash()); //For handling errors


* add the request to any route that you expect errors or success
req.flas('error': 'Please login first')
req.flas('success': 'Please successfully')
