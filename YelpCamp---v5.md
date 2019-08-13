# Objectives
* Creating models for campgrounds and a comments
* Creating data association for campgrounds and comments
* Creating campground using a form
* View all campgrounds
* show details for single campground
# Creating comments for a specific campgrounds

## Comment model
```javascript
var mongoose = require("mongoose");

var commentSchema = mongoose.Schema({
    text: String,
    author: String
});

module.exports = mongoose.model("Comment", commentSchema);
```


## Campgrounds model

* Comment model are embeded into campgrounds model

```javascript
const mongoose = require("mongoose");

let campgroundSchema = new mongoose.Schema({
   name: String,
   image: String,
   description: String,
   comments: [
      {
         type: mongoose.Schema.Types.ObjectId,
         ref: "Comment"
      }
   ]
});

module.exports = mongoose.model("Campground", campgroundSchema);

```

# Creating campgrounds using a form

* ## Creating the html fomr

```html
<% include ../partials/header %>
<div class="container">
    <div class="row">
        <h1 style="text-align: center">Create a New Campground</h1>
        <div style="width: 30%; margin: 25px auto;">
            <form action="/campgrounds" method="POST">
                <div class="form-group">
                    <input class="form-control" type="text" name="name" placeholder="name">
                </div>
                <div class="form-group">
                    <input class="form-control" type="text" name="image" placeholder="image url">
                </div>
                <div class="form-group">
                    <input class="form-control" type="text" name="description" placeholder="description">
                </div>
                <div class="form-group">
                    <button class="btn btn-lg btn-primary btn-block">Submit!</button>
                </div>
            </form>
            <a href="/campgrounds">Go Back</a>
        </div>
    </div>
</div>
<% include ../partials/footer %>
```

# Important points about the form

 ```html
 <form action="/campgrounds" method="POST">
```
* The action specifies the api routes this form is sending the data to.
* This means our API route must match the the path of the action

```html
 <input class="form-control" type="text" name="description" placeholder="description">
 <input class="form-control" type="text" name="name" placeholder="enter name">
 <input class="form-control" type="text" name="image" placeholder="image">
```
* Whatever we type into form will be store into the value of description, image and name
* So in our route we can access the values from the form as 
```javascript
req.body.description
req.body.name
req.body.image
```
* # Creating post route to create campground

```javascript
app.post("/campgrounds", function(req, res){
    // get data from form and add to campgrounds array
    var name = req.body.name;
    var image = req.body.image;
    let desc = req.body.description
    var newCampground = {name: name, image: image, description: desc}

    //Create a new campground and save to DB
    Campground.create(newCampground, (err, newlyVreated) => {
        if(err){
            //console.log(err)
        }else {
            //Redirect back to campground page
            res.redirect('/campgrounds')
        }
    })
    
});

```

# Show more info - Show details about one campground

## Steps

* Our main target is to get the individual id's of the campgrounds/post and put that id into the url, then we create an API/route to take that id in the url to search through our database using findById() and display that data on a page

## Get route to fetch all the campgrounds
```javascript
app.get('/campgrounds', (req, res) => {
    //Get All campgrounds from DB
    Campground.find({}, (err, allCampgrounds)=> {
        if(err){
            console.log(err)
        }else {
            res.render('campgrounds/index', {campgrounds: allCampgrounds})
        }
    })
})

```

* After fetching then we pass the data to the template to display as this

```javascript
 res.render('campgrounds/index', {campgrounds: allCampgrounds})
```

* Next ask yourself, how can i get the individual id's of the campgrounds and put them into url?. This brings what is called  route params

* Before that we have to create a link on the page that display all the campgrounds so that when a user click on the link, it will that id into the url, because this tempalate has all the details including the id.

```javascript
 <a href="/campgrounds/<%= campground._id %>" class="btn btn-primary">More Info</a>
```

```html
<div class="row text-center" style="display:flex; flex-wrap: wrap;">
        <% campgrounds.forEach(function(campground){ %>
            <div class="col-md-3 col-sm-6">
                <div class="thumbnail">
                   <img src="<%= campground.image %>">
                   <div class="caption">
                       <h4><%= campground.name %></h4>
                   </div>
                   <p>
                       <a href="/campgrounds/<%= campground._id %>" class="btn btn-primary">More Info</a>
                   </p>
                </div>
            </div>
        <% }); %>
    </div>
</div>
```

# route parameters

* Any route that has semi-colon : that value becomes the params.

### route with no params
```javascript
app.get('/campgrounds', (req, res) => {
        
)}
```
### route with params
```javascript
app.get('/campgrounds/:id', (req, res) => {
        
)}
```

```javascript
app.get('/campgrounds/:campground_id', (req, res) => {
        
)}
```
* Let's say in our url we have this ```http://localhost:5000/campgrounds/354562fgf35```
* This means our params _**/:id and /:campground_id holds this value 354562fgf35**_
* This means params are variables that holds the value that comes after /
* In our route we can find the params of the /:id and /:campground_id as

## for /:id

```javascript

app.get('/campgrounds/:id', (req, res) => {
    Campground.findById(req.params.id)
})
```
## for /:comment_id
```javascript

app.get('/campgrounds/:comment_id', (req, res) => {
    Campground.findById(req.params.comment_id)
})
```

* # Next, Creating a comment for a particular campground/post

