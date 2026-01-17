
## 🟢 Challenge #1: Change Button Text After Clicking

### 🎯 Goal

When the user clicks the button, the **button text should change**.

---

## 🪜 Step 1: Create the HTML

Create an `index.html` file:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Button Text Change</title>
</head>
<body>

  <button id="actionBtn">Click Me</button>

  <script src="script.js"></script>
</body>
</html>
```

🔹 We added:

* A button
* An `id` so JavaScript can find it
* A link to `script.js`

---

## 🪜 Step 2: Create the JavaScript File

Create a `script.js` file:

```javascript
// Select the button
let button = document.getElementById("actionBtn");
```

📌 This stores the button in a variable.

---

## 🪜 Step 3: Add a Click Event

```javascript
button.addEventListener("click", function () {
  // code will go here
});
```

📌 This tells JavaScript:
“When the button is clicked, run this code.”

---

## 🪜 Step 4: Change the Button Text

Inside the event listener, change the text:

```javascript
button.addEventListener("click", function () {
  button.innerText = "Clicked!";
});
```

---

## ✅ Final JavaScript Code (`script.js`)

```javascript
let button = document.getElementById("actionBtn");

button.addEventListener("click", function () {
  button.innerText = "Clicked!";
});
```

---

## 🧪 Result

* Page loads → button shows **Click Me**
* User clicks → button text changes to **Clicked!**

---

## 🧠 Key Concepts Learned

* `getElementById()` → select HTML element
* `addEventListener()` → listen for user actions
* `innerText` → change content

---

## 🔁 Small Practice Variations

Try changing the text to:

* `"Thanks!"`
* `"You clicked me"`
* `"Done"`

---
