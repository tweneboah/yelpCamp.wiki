## Mongodb and Mongoose
### * Things to know about mongoose
## Schema:

# DATABASE ASSOCIATIONS

A data association is a grouping of related elements. For example:
You can have a group of users that each have a property to define the user's spouse. As each user can only have one spouse, and a spouse can be married to one user, this is a **One-To-One** association.

* ## Embedding Data method

Embedding data is one way of creating data associations. In the context of an online forum, you will have collections of users and collections of posts. With Mongoose, you can create schema for posts and users. To associate a post with a particular user, it becomes necessary to embed the post schema as an Array within the user schema, e.g.:

* ## Target: A User creating many post - One to Many

## STEPS

* Create the schema and the model for post and users.
* For embeded method, a user must be created first, then to create a post you find the user by name findOne({name: 'Emmanuel'}) or the find by ID findbyId(req.params.id)

* Save the user.
* NOTE: We save the user we found using either findOne() or findById()

## POST SCHEMA

```javascript
var postSchema = new mongoose.Schema({
 title: String,
 content: String
});
var Post = mongoose.model("Post", postSchema);

```

## USERS SCHEMA

* To embed post into users schema use the **post schema**
```javascript

var userSchema = new mongoose.Schema({
  email: String,
  name: String,
 ** posts: [postSchema] **
});
var User = mongoose.model("User", userSchema);

```

```javascript
 User.findOne({ name: 'John Smith' }, function(err, user){
    if (err) { 
        console.log(err);
    } else { 
       user.posts.push({ 
title: 'Post Title', 
content: 'Post Content' 
}); 

 user.save(function(err, user) { 

    if (err) { console.log(err);
     } else { 
        
         console.log(user); }
   });

  }

});
```