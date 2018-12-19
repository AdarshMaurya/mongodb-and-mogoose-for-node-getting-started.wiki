## Everything Starts with a Schema
Welcome back. In this module, we will start learning how to build a Mongoose schema. You'll also see that with Mongoose, everything start with a schema. We will discuss and look at an example of a simple Mongoose schema, as well as a more complex schema and discover what data types or schema types are allowed for use in Mongoose. And we'll start the next clip by comparing a traditional related database schema design against what that might look like as a Mongoose schema. Let's take a look at that next.

## Comparison - Relational Database Schema
In this clip, let's do a quick comparison between a relational database schema and what that might look as a Mongoose schema. In order to think about the different approaches we can take between laying out a schema for say SQL Server, Postgres, or MySQL, let's think about something I'm sure we're all familiar with, a quiz. 

On the surface, you would think that a quiz would be pretty simple, right? Just a few questions and some answers. But as you can see from the example schema of what it might look like within SQL Server, it can get more complicated than you might expect. 

We have a table for the Quiz parent record, but a quiz can be part of any number of categories. Say for example, a quiz can be in a category named programming and another named JavaScript, so we will have our QuizCategories in one table and a joint table to allow for our many-to-many relationship. The quiz can have one to many questions, so once again, we separate those off into their own table. Think about it. A quiz can be multiple choice, true/false, perhaps other types too, so we have our QuizQuestionsType table to house the various question types we may need. 

Depending on the question type, we may have many quiz question options available, one or maybe more than one of those questions may be the correct answer. And we could probably normalize this even more, make it even more complex if we wanted, but we already have six tables here for our quiz system, so I think you get the point. 

Now let's take a look at how we may choose to do the exact same thing in MongoDB and how we may structure our Mongoose schema. We're going to store this same information, but all within a single document rather than six different tables. Okay granted, architecturally, you may still find it better to separate out the categories into their own collection of documents, but maybe not. 
```
name
description
isActive
    categories[...]     <- Categories sub-document array
    questions[          <- Questions sub-document array
        questionType
        questionText
            answers [   <- Answers sub-document array
                answerText
                isCorrect
                displayOrder
               ]
             ]

```
It's completely up to you and how you design the application. You can now have an application-first view of things versus molding your application and data access layers to fit your data structure. 

Next, we will have an array of questions, each with their own question type and text and an array of possible answers to choose from. 

Nice and tidy if you ask me. When you need to pull up a quiz document, everything else, categories, questions, answers, it all comes along in one nice package, well, one nice document, that is, as we'll see in the next module on building models from our Mongoose schema.

## Simple Schema Example
Now let's take a look at a simple Mongoose schema example. Let's say we want to build a schema for a customer document. We start off by requiring Mongoose so that we can gain access to the schema object, and next, we'll set up our example customer schema and all of the fields we need. 
```js
const mongoose = require('mongoose');
const customerSchema = new mongoose.Schema({
    name: String,
    address: String,
    city: String,
    state: String,
    country: String,
    zipCode: Number,
    createdOn: Date,
    isActive: Boolean
});

const simpleSchema = new Schema({ fieldName: SchemaType });
```
This customer schema is really flat, and we're only allowing for a single address for this customer. We'll probably want to fix that. But as you can see, the format here is to simply pass in an object into the Schema constructor with the form of fieldName and SchemaType. 

With that said, let's take a look at the allowed schema types, or data types, if you will, within Mongoose. On the left is a list of allowed Mongoose schema types. 
```
            Moongoose Data Types

Mongoose Schema Types - JavaScript Data Types
 String - String
 Number - Number
 Date - Object
 Buffer - Object
 Boolean - Boolean
 Mixed - Object
 ObjectId - Object
 Array - Array(Object)

```

You can see that these nearly directly relate to JavaScript data types. The one Mongoose schema type that may get your curiosity up a little is mixed. Earlier in this course, when I said with MongoDB, you still have the freedom to store whatever you want even if you are using Mongoose. This is the one place that that comes into play. We will not be using the `mixed` schema type in our demo application's schema design, but when you do need the flexibility to store a variety of data types within the same field, you can use the mixed schema type for that. Pretty much whatever you want goes in there. It's just up to you, the developer, to write code to deal with this.

## Complex Schema Example
Let's make the example customer schema we looked at earlier a little more complex now. 
```js
const mongoose = require('mongoose');

//parent customer schema...
const customerSchema = new Schema({
    name:{
        first: String,
        last: String
    },
    address: [addressSchema],
    createdOn: { type: Date, default: Date.now },
    isActive: {type: Boolean, default: true },

});

//child address schema...
const addressSchema = new mongoose.Schema({
    type: String,
    street: String,
    city: String,
    state: String,
    country: String,
    postalCode: Number
});

```
As before, we'll start off by requiring Mongoose to gain access to the Schema object. Now we're going to build out a parent customer schema with the name field split out into first and last names. Notice also that we're allowing for an array of addresses, but what is this `addressSchema`? 

One approach I think you will find useful is to separate out nested schema objects like this. We certainly could have defined the addressSchema details right here inside the address array, but this seems cleaner and more readable to me. 

One more thing to take note of here on this example is how we've now used an object as the schema type for both the createdOn and isActive fields. The object specifies the schema type, but also allows us to specify a default value. Now documents that are created from this schema will have the current date set and the isActive field will initially be set to true. 

Before we open up Visual Studio Code and start building out the schema for our standup meeting notes, let's revisit the quiz example we talked about a little earlier. 
```
name
description
isActive
    categories[...]     <- Categories sub-document array
    questions[          <- Questions sub-document array
        questionType
        questionText
            answers [    <- Answers sub-document array
                answerText
                isCorrect
                displayOrder
               ]
             ]

```
You may have noticed the naming convention used in the example where we called the field questionType rather than just naming the field type. If you were to build out a Mongoose schema for a quiz document, it would probably look something like this. 
```js

const mongoose = require(''mongoose');

// Pre-defined sub-documents ...
const subCategory = {
    name: String,
    description: String,
    isActive: Boolean
};

const subAnswers = {
    answerText: String,
    isCorrect: Boolean,
    displayOrder: Number
};

const subQuestions = {
    questionType: String,
    questionText: String,
    answers: [subAnswers]
};

// Define main document schemas...
const quizSchema = new mongoose.Schema({
    name: String,
    description: String,
    isActive: Boolean,
    categories: [subCategory],
    questions: [subQuestions]
});

```
Again, notice the subdocuments are separated out into their own Schema objects. We're going to use this schema as an example of when things can unexpectedly go wrong for you based on how you may have named a field. You may have looked at this example earlier and said to yourself well, I would just have named it type rather than questionType, and that makes sense to me too. In a Mongoose schema, the use of `type` has a special meaning. 

As we saw earlier in this more complex customerSchema example, when we supplied a default value to the createdOn property, we specified an object as the schema type.

But as we can see here, part of that object needs to be the data type the property will be cast to. In this example, it was cast to a Date data type with a default value of Date.now. Let's take a look at the previous quiz example, only this time, with the subQuestions schema property named type, which sounds better and makes sense. 
```js

const mongoose = require(''mongoose');

// Pre-defined sub-documents ...
const subCategory = {
    name: String,
    description: String,
    isActive: Boolean
};

const subAnswers = {
    answerText: String,
    isCorrect: Boolean,
    displayOrder: Number
};

const subQuestions = {
    type: String,
    questionText: String,
    answers: [subAnswers]
};

// Define main document schemas...
const quizSchema = new mongoose.Schema({
    name: String,
    description: String,
    isActive: Boolean,
    categories: [subCategory],
    questions: [subQuestions]
});

```
But what Mongoose is going to do is look at that property and say oh, I'm supposed to cast this question array as type String, and that's exactly what Mongoose will do. As you can see from this example document, that would be saved to MongoDB. If we attempted to use this schema, the desired results are not there. We're missing our question array and the answers array within each question object too. Not good. 
```json
"_id":ObjectId("363b33cef67229fbef677"),
"name":"Test Quiz",
"description": "Test Quiz long descripton..."
"isActive": true,
"questions":[
 "[object Object]",   <--- Problem
 "[object Object]"    <--- Problem
],
// abbreviated for brevity
```
But you need, or want, the property to be called type, so how do we accomplish this? Here we are again with the same schema, and we've retained the property name of type in the subQuestions schema object, but here is the key difference. 
```js

const mongoose = require(''mongoose');

// Pre-defined sub-documents ...
const subCategory = {
    name: String,
    description: String,
    isActive: Boolean
};

const subAnswers = {
    answerText: String,
    isCorrect: Boolean,
    displayOrder: Number
};

const subQuestions = {
    type: { type: String },
    questionText: String,
    answers: [subAnswers]
};

// Define main document schemas...
const quizSchema = new mongoose.Schema({
    name: String,
    description: String,
    isActive: Boolean,
    categories: [subCategory],
    questions: [subQuestions]
});

```

We're passing in an object just like we saw before with the customerSchema example. Now our document is saved to MongoDB as we would expect. You can see the questions array, the type, and text properties, as well as the answers array now, and that's much better. 
```json
"_id":ObjectId("363b33cef67229fbef677"),
"name":"Test Quiz",
"description": "Test Quiz long descripton..."
"isActive": true,
"questions":[
 "type":"Multiple-Choice",
 "text":"What is your favorite color?",
 "_id": OnjectId("363b345cef629fbef45677"),
],
// abbreviated for brevity
```
It's a problem that's easy to cause, but now you know how to easily correct it too. If you need a property to be named type, just be sure to pass in an object for the schema type, as shown here, and things will work out as expected.

## Demo: Building the Stand-up Notes Schema
Now that we've looked at simple and more complex schemas in this module, it's time to start developing the schema files we will need for our demo application. 

We're going to want to create three new files, 
- `standup.js`, which will be the schema file that models what data we want to store in our meeting notes; 
- `teamMember.js` for when we're selecting who is entering the note from a drop-down list; and 
- `project.js`, which we will use to retrieve a list of actor projects. 

We will create these schema files within a model folder. The reason for this is because as shown earlier in this module, the models we will need will be built from these schema files, so it just feels right to put these in a folder named model.

Before we open up Visual Studio Code, let's do a quick review of the finished demo application. 

Just in way of review, here is the dialog used to create a new standup note. Let's analyze what data we need to capture, and as such, set up in our Mongoose schema files. 

- We will need to create a field for the team member's name; 
- Another for the project they've done work on; 
- And fields for the work completed yesterday, work they plan on doing today, and lastly, a field to capture any impediments that they've experienced. 

Earlier, it was said that we will only be showing the 12 newest notes, so you would think that we should have some type of Date field here. If you recall, we can set a default value on a Schema field, and that's exactly what we will do for the createdOn date value. 

So there's no need to ask the user for this data. There are two other schema files that we need to create, one is for team members, which supplied data for this drop-down list. The last schema file is for the list of active projects. 

Notice I keep saying active. So besides just having the name of a project, we'll also want to have a field that indicates whether the project is active or not. The rest of these fields belong to the previously mentioned standup schema. 

It's time to open up Visual Studio Code now and get these files created. To start with, under the server folder, let's create a new folder and name that models. Next, add a new file and name that standup.js. We need to bring in Mongoose to each of these schema files so const mongoose = require mongoose. Now let's create a new Mongoose schema and name this standupSchema. From what we just reviewed in the demo application, we will want these fields, teamMember; and we'll want to use an object for the type, setting the type to String; project; and since this is also of type String, I'll just copy this object; workYesterday; workToday; and createdOn with a type of Date; and here, we'll supply a default value of Date.now. 
```js
const mongoose = require('mongoose')

const standupSchema = new mongoose.Schema({
    teamMembber: { type: String },
    project: { type: String },
    workYesterday: { type: String },
    createdOn: { type: Date, default: Date.now }
})

```
You may notice that we are not defining an id field here, but you probably also noticed we had an _id field in the MongoDB document that we looked at earlier in the course using Studio 3T. So where is that _id field coming from if we're not defining it here? If you do not define and id field, Mongoose will create one for you automatically by default with the schema type of ObjectId. 
```json
_id:{ type:mongoose.Schema.Types.ObjectId }
```
While a document's id field can be anything unique, including another object, generally, you'll want to let MongoDB create the id field for you as an object id. 

If, for some reason, you find that you do not want or need an id field, you can disable that by passing in a second argument to the schema constructor with the field name of _id set to false. I'll demonstrate this by setting up a schema we'll call noIdSchema. Let's give this schema one field name with the type set to String and the _id property set to false. This is what prevents Mongoose from having MongoDB create a default _id field. 
```js
const mongoose = require('mongoose')

const standupSchema = new mongoose.Schema({
    teamMembber: { type: String },
    project: { type: String },
    workYesterday: { type: String },
    createdOn: { type: Date, default: Date.now }
})

// Disabled _id schema example
const noIdSchema = new mongoose.Schema(
    { name: String },
    { _id: false }
)
```
What you see above for the standupSchema is a fairly common way of defining a schema in Mongoose, but it's not the only way. 

The Mongoose schema object also provides you with an add method where you can keep adding key-value pairs to the schema as needed. To demonstrate this, I'll create an empty example schema object and then use this new schema's add method to add just the teamMember field type String. If so desired, you can add each field separately this way. So why might you want to do that? Let's explore a contrived example of adding in a field based upon some business rule. I'll comment this out first, and I'll set up a variable named useFullName, and just to demonstrate this, set it to true. This normally would be a real business rule here. 
```js
// User Schema.add() example
let exampleSchema = new mongoose.Schema

//exampleSchema.add({ teamMember: String })
const useFullName = true // Some business logic here 

if (useFullName) {
    exampleSchema.add({
        teamMember: {
            first: String,
            last: String
        }
    })
} else {
    exampleSchema.add({ teamMember: String })
}
```
If useFullName is true, then we will add a field to the exampleSchema like this where the teamMember object has first and last name properties split out; otherwise, we could just add in the teamMember field as we did above before. 

Can you think of some use cases where adding in fields into the schema conditionally could be helpful like this? Just keep in mind that the documents stored in MongoDB will vary in shape and that it's up to you, the developer, to build code to accommodate those differences. 

This code was just for example purposes and not something we'll actually want in the standupSchema, so I'll delete this now. Before we move on to the next schema file, do you notice anything missing in this one? Yeah, oops. We need a field for impediments here. Okay, sorry about that. 

Now in the models folder, add a new file and name it project.js. As before with the standupSchema, we need to require mongoose and set up a new schema we'll name projectSchema with a name field of type String, a description field also of type String, isActive of type Boolean used to determine if a project is active or not, and we can set a default value here of true. 
```js
// Project Model

const mongoose = require('mongoose')

const projectSchema = new mongoose.Schema({
    name: { type: String },
    description: { type: String },
    isActive: { type: Boolean, default: true }
})
```
That's all we should need for this schema. So saving that and moving back over to the models folder, New File again, and name this one teamMember.js, require mongoose as before, name the new Mongoose schema teamMemberSchema, and besides the _id that comes along for the ride automatically for us, we should only need this name field here of type String. 
```js
// TeamMember

const mongoose = require('mongoose')

const teamMemberSchema = new mongoose.Schema({
    name: { type: String }
})
```
In the next module, we'll come back and further develop these schema files and export models from them, but for now, we should be in pretty good shape.