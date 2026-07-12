<h1>
  <span class="prefix">MEN Stack CRUD App - Extra</span>
  <span class="headline">Fruits</span>
</h1>

# Add Categories to Fruits

Our fruits currently have two pieces of information:

* A name
* Whether they are ready to eat

Next, we will add a **category** to each fruit.

Examples of fruit categories include:

* Citrus
* Berry
* Tropical
* Stone Fruit
* Melon
* Other

We will use a Mongoose **enum** to control which categories can be saved.

---

## What is an enum?

An **enum** is a list of allowed values.

For example, imagine that our fruit category field only allows these values:

```js
['citrus', 'berry', 'tropical']
```

Mongoose will allow this:

```js
category: 'berry'
```

However, Mongoose will reject this:

```js
category: 'vegetable'
```

Using an enum helps keep our database consistent.

Without an enum, users might enter several different versions of the same category:

```txt
Berry
berry
berries
Berries
```

With an enum, we decide exactly which values are allowed.

> 💡 An enum works well when users should choose from a small, fixed list of options.

---

## 1. Update the Fruit Model

Open:

```txt
models/fruit.js
```

Add a new `category` property to the fruit schema:

```js
const mongoose = require('mongoose')

const fruitSchema = new mongoose.Schema({
    name: {
        type: String,
        required: true,
    },
    isReadyToEat: {
        type: Boolean,
        required: true,
    },
    category: {
        type: String,
        required: true,
        enum: [
            'citrus',
            'berry',
            'tropical',
            'stone-fruit',
            'melon',
            'other',
        ],
    },
})

const Fruit = mongoose.model('Fruit', fruitSchema)

module.exports = Fruit
```

Let us look more closely at the new property:

```js
category: {
    type: String,
    required: true,
    enum: [
        'citrus',
        'berry',
        'tropical',
        'stone-fruit',
        'melon',
        'other',
    ],
}
```

### `type: String`

The category will be stored as text.

```js
category: 'berry'
```

### `required: true`

Every new fruit must have a category.

### `enum`

The value must match one of the strings inside the enum array.

```js
enum: [
    'citrus',
    'berry',
    'tropical',
    'stone-fruit',
    'melon',
    'other',
]
```

> 🚨 Enum values must match exactly. For example, `'Berry'` and `'berry'` are different strings.

---

## 2. Add a Category Select to the New Form

Open:

```txt
views/new.ejs
```

Add a `<select>` element inside the form:

```html
<label for="category">Category:</label>

<select name="category" id="category" required>
    <option value="">Select a category</option>
    <option value="citrus">Citrus</option>
    <option value="berry">Berry</option>
    <option value="tropical">Tropical</option>
    <option value="stone-fruit">Stone Fruit</option>
    <option value="melon">Melon</option>
    <option value="other">Other</option>
</select>
```

A `<select>` gives the user a list of choices.

Each `<option>` has two parts:

```html
<option value="berry">Berry</option>
```

The text between the tags is what the user sees:

```txt
Berry
```

The `value` is what is sent to the server:

```js
req.body.category
```

In this example, the value will be:

```js
'berry'
```

The values in the form must match the values in our Mongoose enum.

---

## 3. Add the Category to the Create Route

Our form now sends a category, but our server must add it to `fruitData`.

Find the create route in `server.js`:

```js
app.post('/fruits', async (req, res) => {
```

Add this line:

```js
fruitData.category = req.body.category
```

The completed route should look like this:

```js
app.post('/fruits', async (req, res) => {
    const fruitData = {}

    fruitData.name = req.body.name
    fruitData.category = req.body.category

    if (req.body.isReadyToEat === 'on') {
        fruitData.isReadyToEat = true
    } else {
        fruitData.isReadyToEat = false
    }

    const createdFruit = await Fruit.create(fruitData)

    res.redirect('/fruits')
})
```

When the user submits the form, `req.body` may look like this:

```js
{
    name: 'Orange',
    category: 'citrus',
    isReadyToEat: 'on'
}
```

We copy the category into our new object:

```js
fruitData.category = req.body.category
```

Mongoose then checks that the category is included in the enum before saving it.

---

## 4. Display the Category

Open:

```txt
views/show.ejs
```

Display the category somewhere on the page:

```html
<p>Category: <%= foundFruit.category %></p>
```

You can also display it in `views/index.ejs`:

```html
<p>Category: <%= fruit.category %></p>
```

Use the variable name that matches your `forEach` loop.

For example:

```html
<% allFruits.forEach((fruit) => { %>
    <article>
        <h2>
            <a href="/fruits/<%= fruit._id %>">
                <%= fruit.name %>
            </a>
        </h2>

        <p>Category: <%= fruit.category %></p>
    </article>
<% }) %>
```

---

## 5. Add the Category to the Edit Form

Open:

```txt
views/edit.ejs
```

Add another `<select>`:

```html
<label for="category">Category:</label>

<select name="category" id="category" required>
    <option
        value="citrus"
        <%= foundFruit.category === 'citrus' ? 'selected' : '' %>
    >
        Citrus
    </option>

    <option
        value="berry"
        <%= foundFruit.category === 'berry' ? 'selected' : '' %>
    >
        Berry
    </option>

    <option
        value="tropical"
        <%= foundFruit.category === 'tropical' ? 'selected' : '' %>
    >
        Tropical
    </option>

    <option
        value="stone-fruit"
        <%= foundFruit.category === 'stone-fruit' ? 'selected' : '' %>
    >
        Stone Fruit
    </option>

    <option
        value="melon"
        <%= foundFruit.category === 'melon' ? 'selected' : '' %>
    >
        Melon
    </option>

    <option
        value="other"
        <%= foundFruit.category === 'other' ? 'selected' : '' %>
    >
        Other
    </option>
</select>
```

The edit form should show the fruit's current category.

We do that with this condition:

```ejs
<%= foundFruit.category === 'berry' ? 'selected' : '' %>
```

This checks whether the fruit's category is `'berry'`.

When it is true, EJS adds the `selected` attribute:

```html
<option value="berry" selected>Berry</option>
```

When it is false, EJS adds an empty string.

This pattern allows the correct option to be selected when the edit page first loads.

---

## 6. Add the Category to the Update Route

Find the update route:

```js
app.put('/fruits/:fruitId', async (req, res) => {
```

Add the category to `fruitData`:

```js
fruitData.category = req.body.category
```

Update the Mongoose options to include `runValidators: true`:

```js
const updatedFruit = await Fruit.findByIdAndUpdate(
    req.params.fruitId,
    fruitData,
    {
        new: true,
        runValidators: true,
    }
)
```

The completed route should look like this:

```js
app.put('/fruits/:fruitId', async (req, res) => {
    const fruitData = {}

    fruitData.name = req.body.name
    fruitData.category = req.body.category

    if (req.body.isReadyToEat === 'on') {
        fruitData.isReadyToEat = true
    } else {
        fruitData.isReadyToEat = false
    }

    const updatedFruit = await Fruit.findByIdAndUpdate(
        req.params.fruitId,
        fruitData,
        {
            new: true,
            runValidators: true,
        }
    )

    res.redirect(`/fruits/${req.params.fruitId}`)
})
```

### Why do we add `runValidators: true`?

Mongoose automatically checks validation rules when we use:

```js
Fruit.create()
```

However, update methods such as `findByIdAndUpdate()` do not always run schema validators unless we ask them to.

```js
runValidators: true
```

This tells Mongoose to check rules such as:

* `required`
* `enum`
* Minimum or maximum values
* Other schema validation rules

> 🧠 Use `runValidators: true` when using Mongoose update methods.

---

## 7. Test the Feature

Start the server:

```bash
nodemon
```

Open the new fruit page:

```txt
http://localhost:3000/fruits/new
```

Create a fruit with the following information:

```txt
Name: Lemon
Category: Citrus
Ready to Eat: Yes
```

Confirm that:

1. The fruit is saved.
2. The category appears on the index page.
3. The category appears on the show page.
4. The edit form displays the current category.
5. You can change the category and save the fruit.

---

## Existing Fruits

Fruits created before we added the category field may not have a category.

You can edit each existing fruit and give it a category.

You could also delete your existing test data and create new fruits using the updated form.
