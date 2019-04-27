## Overview

This is where the industry seems to be heading. Companies, especially large ones such as Amazon and GitHub are moving towards service based architecture. In a nutshell, services break up your application logic into small reusable chunks. Indeed, this is an architecture that can scale indefinitely.

The services is where all the messy business logic lives. These are as ‘fat’ as needed and smart - brains of the app. They take in inputs from the controller, which ultimately came from the user. The service may then interface with the database, external APIs or even other services to get more data or persist the processed input. The service may then do more processing on results of databases, APIs, other services etc. and pass the final result back to the controller.

## What gets generated

```
$ sapphire g user
```

In **user.service.js** we have:

```javascript
"use strict";

// NOTE: to implement multi document relationships, please read the commented out sections of code.
// Changes only need to happen to indexUser() and showUser()
// methods, the other methods will work without modification as the reference arrays are
// imbedded in request bodies directly.

const mongoose = require("mongoose");

// main model
const User = mongoose.model("User");

// if you want to have multi document relationship, the commented out lines
// below are an example of imports you need to add for referencing to work.

// // referenced models
// const Book = mongoose.model("Book");
// const Hobby = mongoose.model("Hobby");

exports.indexUser = async references => {
  try {

    let query = {};

    // if you want to have multi document relationship, uncommented the lines
    // below and send an array of references from the front end in a format:

    // references: [
    //   { ref: 'books', id: '5cc0024b1dfa620d8c16e336' },
    //   { ref: 'hobbies', id: '5cc0bc27a4f1992943633f1f' },
    // ]
    // NOTE: this asssumes that your reference arrays in User model schema are
    // called 'books' and 'hobbies'.

    // // for looking up any User that has a reference to a particular model
    // if (references)
    //   references.forEach(reference => {
    //     reference = JSON.parse(reference);
    //     query[reference.ref] = reference.id;
    //   });

    const user = await User.find(query);
    return user;
  } catch (err) {
    return err;
  }
};

exports.createUser = async user => {
  try {
    const newUser = new User(user);
    const savedUser = await newUser.save();
    return savedUser;
  } catch (err) {
    return err;
  }
};

exports.showUser = async userId => {
  try {
    let user = await User.findById(userId);

    // if you want to have multi document relationship, the commented out lines
    // below are an example of code you need to add for referencing to work.

    // user = user.toObject({ virtuals: true });
    // // prefer to make separate query over populate() to make sure that the
    // // 16 MB document size limit is not hit!

    // // replace references array with actual values
    // user.books = await Promise.all(user.books.map(bookId => Book.findById(bookId)));
    // user.hobbies = await Promise.all(user.hobbies.map(hobbyId => Hobby.findById(hobbyId)));

    return user;
  } catch (err) {
    return err;
  }
};

exports.updateUser = async (userId, newUserBody) => {
  try {
    const updatedUser = await User.findOneAndUpdate({ _id: userId }, newUserBody, { new: true });
    return updatedUser;
  } catch (err) {
    return err;
  }
};

exports.deleteUser = async userId => {
  try {
    const result = await User.deleteOne({ _id: userId });
    return { message: "user successfully deleted", result };
  } catch (err) {
    return err;
  }
};    
```

## Example: User and Hobby

The comments above should hopefully be a sufficient self explanatory guide, please give feedback if they aren't! Either way, here's a more detailed explanation as an example.

Only the index and show endpoints need any special consideration. In create, update and delete endpoints, the reference array is dealt with at the api caller level as it is embedded in the body of the request. Note that by reference array in the body of the request, I'm directly referring to for e.g. **hobbies** field found in User schema, not the special **references** array that's only needed for the index endpoint!

The back end supports the most open relationship, many-to-many, by default. It's up to the api caller and/or the api developer to add restrictions to force it into one-to-many or one-to-one.

### indexUser

In the service file you have a query object. If this is empty then it will get all the users. If a special **references** parameter is provided, the service loops over it to construct a new query object. This query object will search for every user that has a particular reference to a particular model.

```javascript
exports.indexUser = async references => {
    let query = {};

     // for looking up any User that has a reference to a particular model
     if (references)
       references.forEach(reference => {
         reference = JSON.parse(reference);
         query[reference.ref] = reference.id;
       });

    const user = await User.find(query);
    return user;
}
```

When making a **GET** request to **/api/v1/user** you have the option of passing no parameters, or array of references which can be used to filter users.

### One (or Many) to One, User 1:1 Hobby

This sample front end request builds the references object array. It will find any one (or more) users that have a certain book and hobby. By default nothing will stop the back end assigning the same book to a different user, which will result in this query returning more than one result. It is up to the back end developer to add extra service logic to prevent this at the service level!

```javascript
  const response = await axios.get('api/v1/user', {
    params: {
      references: [
        { ref: 'books', id: '5cc0024b1dfa620d8c16e336' },
        { ref: 'hobbies', id: '5cc0bc27a4f1992943633f1f' },
      ],
    },
    headers: { /* ... */ },
  });
```

### One (or Many) to Many, User 1:m Hobby

This request will fetch one (or more) users that has/have multiple hobbies.

```javascript
  const response = await axios.get('api/v1/user', {
    params: {
      references: [
        { ref: 'books', id: '5cc0024b1dfa620d8c16e336' },
        { ref: 'hobbies', id: '5cc0bc27a4f1992943633f19' },
        { ref: 'hobbies', id: '5cc0bc27a4f1992943633f1f' },
        { ref: 'hobbies', id: '5cc0bc27a4f1992943633f1a' }
      ],
    },
    headers: { /* ... */ },
  });
```

### Many to Many, User m:n Hobby

The back end can readily find and return multiple users that have a certain hobby(s) as seen in above queries.

### showUser

```javascript
exports.showUser = async userId => {
    let user = await User.findById(userId);

    // >>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>> relationship logic
    user = user.toObject({ virtuals: true });

    user.books = await Promise.all(user.books.map(bookId => Book.findById(bookId)));
    user.hobbies = await Promise.all(user.hobbies.map(hobbyId => Hobby.findById(hobbyId)));
    // <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<< relationship logic

    return user;
};
```

Normally without the relationship logic, the show endpoint will find a user with certain id and return it. With a little extra logic, the user's array of references is populated by looping over and making further queries to mongoose to fetch one (or more) books and hobbies and insert them into the user object before returning user. Again, it's apparent that the service makes no discrimination whether there's one or more references in the array and will return everything. It's up to the api developer to add extra logic to restrict this if needed.

## Why not populate()?

You may think that it might be better to use populate instead of making separate requests. The issue with populate() is that the populated items are directly embedded into the same user Mongo BSON object before returning from the query. The problem here is that there is a limit of 16 MB to the document size! Converting to a regular JavaScript object and populating manually like so will have no such limitations. Sapphire aims to be generic in this regard and facilitate arbitrarily large object returns to api calls.

Of course, you're free to disregard all of this and add populate() if you wish. That freedom is, after all, the point of Sapphire.

## One Service, Many-to-Many

You may have noticed at this point that there is a many to many relationship, yet there's no service logic to support this in hobby or book model. That's because it's not needed! It is a better idea to keep a single set of references in one place e.g. user referencing book(s), rather than keeping two sets of references e.g. user referencing book(s) and book referencing user(s). The nature of NoSQL mongoose, compared to that of say SQL Postgres is that it's generally harder to keep the state consistent due to _eventual_ consistency of NoSQL databases. Thus references can go out of sync much easier the more of them you have.

But how do you query?

**e.g. get a user with all his/her books**

This is obvious, make a GET request for a user given an id **/api/v1/user/345b5hj4jn43kj5n3**. This will fetch a user and populate all of his/her books before returning as mentioned previously.

**e.g. get all users that have a book(s)**

Here you construct the special **references** object and populate it with **book(s) id(s)**. Then make GET request to **/api/v1/user**.

## Why not generate inter model relationships too?

Good question and there _was_ a prototype for this feature in the works. What was discovered is that it would add quite a bit more complexity to services than seemingly needed, especially because only the index and show endpoints need any special consideration and it is trivial to uncomment and add the few extra lines of code needed to wire up the inter model relationships manually.

The generation may still come eventually, but for now, this will have to do.