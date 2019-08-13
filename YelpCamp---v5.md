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