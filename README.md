# Mongoose Checkpoint

This project demonstrates basic MongoDB database management with Mongoose. It connects to a MongoDB Atlas database, defines a `Person` model, and implements the required create, read, update, delete, and query-chain operations.

## Requirements

- Node.js
- MongoDB Atlas database
- A private `.env` file containing your MongoDB connection string

## Installation

Install the project dependencies:

```bash
npm install
```

The project uses:

- `mongoose`
- `mongodb`
- `dotenv`

## Environment Setup

Create a `.env` file in the project root and add your MongoDB Atlas URI:

```env
MONGO_URI="your_mongodb_atlas_connection_string"
```

Make sure there is no space before or after the `=` sign. The `.env` file is ignored by Git so the database URI stays private.

## Database Connection

The database connection is handled in `index.js`:

```js
mongoose.connect(mongoUri, {
  useNewUrlParser: true,
  useUnifiedTopology: true,
});
```

## Person Model

The `Person` schema uses the required checkpoint prototype:

```js
{
  name: {
    type: String,
    required: true,
  },
  age: Number,
  favoriteFoods: [String],
}
```

## Implemented Checkpoint Tasks

The following functions are exported from `index.js`:

| Task | Function |
| --- | --- |
| Create and save one person | `createAndSavePerson(done)` |
| Create many people | `createManyPeople(arrayOfPeople, done)` |
| Find people by name | `findPeopleByName(personName, done)` |
| Find one person by favorite food | `findOneByFood(food, done)` |
| Find one person by ID | `findPersonById(personId, done)` |
| Find, edit, then save | `findEditThenSave(personId, done)` |
| Find one and update age | `findAndUpdate(personName, done)` |
| Remove one person by ID | `removeById(personId, done)` |
| Remove all people named Mary | `removeManyPeople(done)` |
| Chain query helpers | `queryChain(done)` |

## Notes

- The code uses callback-style Mongoose methods as requested in the checkpoint.
- `favoriteFoods` is declared as `[String]`, so adding `"hamburger"` with `.push()` works without needing `markModified()`.
- The source code includes comments explaining each checkpoint operation before submission.

