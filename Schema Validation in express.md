
# Joi Schema Validation in Express.js

> Joi is a JavaScript library used to validate user-submitted data before storing it in the database.

## 1. Why do we need Joi?

- Prevent invalid data from entering the database.
- Check required fields.
- Validate data types and values.
- Provide meaningful validation errors.

## 2. Installation

```bash
npm install joi
```

Import Joi:

```javascript
const Joi = require("joi");
```

---

## 3. Creating a Joi Schema

A schema defines the structure and validation rules for incoming data.

**Example: `Schema.js`**

```javascript
const Joi = require("joi");

const schema = Joi.object({
    listing: Joi.object({
        title: Joi.string().required(),
        description: Joi.string().required(),
        image: Joi.string().allow("", null),
        location: Joi.string().required(),
        country: Joi.string().required(),
        price: Joi.number().required().min(0)
    }).required()
});

module.exports = schema;
```

### Important Joi Methods

| Method | Purpose |
| :--- | :--- |
| `Joi.string()` | Accepts string values |
| `Joi.number()` | Accepts numeric values |
| `Joi.boolean()` | Accepts boolean values |
| `Joi.object()` | Defines an object |
| `.required()` | Field must be present |
| `.min(0)` | Minimum value is 0 |
| `.max(100)` | Maximum value is 100 |
| `.allow("", null)` | Allows empty string and null |
| `.email()` | Validates email format |
| `.uri()` | Validates URI format |
| `.optional()` | Field is not required |

> **Remember:** `.required()` is a method, so parentheses are necessary.

---

## 4. Nested Schema Validation

In our Dwellora project, the schema expects a nested object.

```javascript
const schema = Joi.object({
    listing: Joi.object({
        title: Joi.string().required(),
        price: Joi.number().required()
    }).required()
});
```

Therefore, the request body must have this structure:

```javascript
{
    listing: {
        title: "My House",
        price: 5000
    }
}
```

### How does an HTML form send nested data?

Use square brackets in input names:

```html
<input name="listing[title]">
<input name="listing[price]">
```

And use:

```javascript
app.use(express.urlencoded({ extended: true }));
```

Express parses these fields into a nested object.

**Important:** The structure of the Joi schema must match the structure of `req.body`.

---

## 5. Validating Data in Express

Import the schema:

```javascript
const schema = require("./Schema.js");
```

Use it inside the POST route:

```javascript
app.post("/listings/new", wrapAsync(async(req, res, next) => {

    const result = schema.validate(req.body);

    if (result.error) {
        throw new ExpressError(result.error.message, 400);
    }

    const { title, description, price, location, country, image } = req.body.listing;

    const newList = new listing({
        title,
        description,
        price,
        location,
        country,
        image
    });

    await newList.save();

    res.redirect("/listings");
}));
```

### Understanding `schema.validate()`

```javascript
const result = schema.validate(req.body);
```

It returns an object containing validation results.

- If validation succeeds: `result.error` is `undefined`.
- If validation fails: `result.error` contains the validation error.

To access the error message:

```javascript
result.error.message
```

---

## 6. Custom Error Handling

We use a custom `ExpressError` class to send validation errors to the global error handler.

**Example: `ExpressError.js`**

```javascript
class ExpressError extends Error {
    constructor(message, status) {
        super(message);
        this.status = status;
    }
}

module.exports = ExpressError;
```

Throw the error:

```javascript
throw new ExpressError(result.error.message, 400);
```

Global error handler:

```javascript
app.use((err, req, res, next) => {
    const {
        message = "Some Error Occurred",
        status = 500
    } = err;

    res.status(status).send(message);
});
```

> **Important:** Always pass arguments in the correct order: `message, status`.

---

## 7. Complete Validation Flow

1. User submits the HTML form.
2. Express receives the form data through `req.body`.
3. Joi validates the incoming data against the defined schema.
4. If validation fails, a custom error is thrown.
5. `wrapAsync` forwards the error using `next(err)`.
6. Global error-handling middleware handles the error.
7. If validation succeeds, data is saved to MongoDB.

---

## 8. Common Mistakes and Their Solutions

| Mistake | Correction |
| :--- | :--- |
| `.required` | `.required()` |
| `descripton` | `description` |
| `Schema.validate()` when imported as `schema` | `schema.validate()` |
| `result.error()` | `result.error.message` |
| Passing `req.body` fields directly when schema is nested | Use `req.body.listing` |
| Using `name="title"` for nested schema | Use `name="listing[title]"` |
| `new ExpressError(400, message)` | `new ExpressError(message, 400)` |
| Using plain JS object instead of `Joi.object()` for nested validation | Use `Joi.object({...})` |

---

## 9. Joi vs Mongoose Validation

| Joi | Mongoose |
| :--- | :--- |
| Validates incoming user data | Validates data before saving to MongoDB |
| Works at the request level | Works at the database model level |
| Helps reject invalid requests early | Protects database-level data integrity |
| Defined separately | Defined inside the Mongoose schema |

**Best Practice:** Use both Joi and Mongoose validation. They serve different purposes.

---

## 10. Key Takeaways

- Joi validates incoming data before database insertion.
- `Joi.object()` creates an object schema.
- `.required()` makes a field mandatory.
- `schema.validate(req.body)` checks submitted data.
- `result.error` tells us whether validation failed.
- Nested schemas require matching nested form input names.
- Always handle validation errors through Express error middleware.

---

## 11. Test Your Understanding

- [ ] Why do we use `listing[title]` instead of `title` in our HTML form?
- [ ] What does `result.error` contain when Joi validation fails?
- [ ] Why did our Invalid status code error occur?
- [ ] What is the difference between Joi and Mongoose validation?
