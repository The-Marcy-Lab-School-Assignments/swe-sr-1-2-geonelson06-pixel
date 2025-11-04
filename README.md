# swe-sr-1-2

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

You are building an app and have to store data about user profiles. Each user profile is represented by an Object with an `id`, `username` and `password`. Below you will find two ways of grouping together these user objects, an array of objects and an object of objects:
```js
const usersArray = [
  {
    id: 214,
    username: 'Spongebob',
    password: 'dandelion'
  },
  {
    id: 592,
    username: 'Squidward',
    password: 'clarinet'
  },
  {
    id: 723,
    username: 'Patrick',
    password: 'whoareyoupeople???'
  }
]

const usersObject = [
  Spongebob: {
    id: 214,
    username: 'Spongebob',
    password: 'dandelion'
  },
  Squidward: {
    id: 592,
    username: 'Squidward',
    password: 'clarinet'
  },
  Patrick: {
    id: 723,
    username: 'Patrick',
    password: 'whoareyoupeople???'
  }
]
```

Compare and contrast these two options. Which would _you_ choose and why? What are the tradeoffs of each container? Consider how the container you choose makes it easy / difficult to find a user, to iterate through the users, etc...

### Response

When deciding how to store user data, both an array of objects and an object of objects have their own strengths and weaknesses. An array of objects is great when you need to keep your data ordered or when you plan to display or loop through every user. With this approach, it’s easy to use array methods like .map() or .forEach() to list all the users or perform actions on each one. However, if you need to find a specific user by their username or ID, you have to search through the entire array, which can be slower as the list grows.

On the other hand, an object of objects allows for very fast lookups. You can access a user directly by their username, such as usersObject['Patrick'], without looping through the entire dataset. This makes it ideal for situations where you frequently need to find, update, or delete specific users, such as checking login information. However, this structure is less convenient for looping through every user, since you would need to use methods like Object.values() or Object.keys(). It also doesn’t maintain a strict order and requires each username to be unique, since keys in an object cannot repeat.

Overall, the choice depends on what your app needs to do most often. If you mostly need to display or sort through all users, an array of objects is the better choice. But if you often need to quickly look up or modify a specific user, an object of objects is more efficient.