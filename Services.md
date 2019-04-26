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

The comments should hopefully be a sufficient self explanatory guide, please give feedback if they aren't! Either way, here's a more detailed explanation.

## Example: User and Hobby

### One to One, User 1:1 Hobby

wip...

### One to Many, User 1:m Hobby

wip...

### Many to Many, User m:n Hobby

wip...

## Why not generate inter model relationships too?

Good question and there _was_ a prototype for this feature in the works. What was discovered is that it would add quite a bit more complexity to services than seemingly needed, especially because only the index and show endpoints need any special consideration and it is trivial to uncomment and add the few extra lines of code needed to wire up the inter model relationships manually.

The generation may still come eventually, but for now, it will have to do.