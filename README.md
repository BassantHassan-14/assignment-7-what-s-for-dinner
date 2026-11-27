# 🍽️ What's For Dinner

A responsive recipe web app that solves the daily question: **"What should I cook tonight?"**
Every click on *Try Another Recipe* shows a random dish with its ingredients, instructions, nutrition facts, and chef's tips.

> Assignment 7: built with HTML, CSS, Bootstrap 6, and vanilla JavaScript.

## 🔗 Live Demo

[View the project](https://bassanthassan-14.github.io/assignment-7-what-s-for-dinner/)

## ✨ Features
- 🎲 Random recipe on page load and on every **Try Another Recipe** click
- 🔁 Never repeats the same recipe twice in a row
- 📋 Four tabs for each recipe: **Ingredients, Instructions, Nutrition, Chef's Tips**
- ⭐ Rating, review count, difficulty level, and cuisine category
- ⏱️ Prep time, cook time, and servings at a glance
- ⚠️ **Extended Preparation Time** warning when prep + cook time is more than 45 minutes
- 📱 Responsive design with a collapsible navigation menu on small screens
- 🍳 13 recipes across Seafood, Asian, Italian, Mediterranean, and American cuisines

## 🛠️ Built With
- HTML5
- CSS3 (custom styles + media queries)
- Bootstrap
- JavaScript (ES6, no frameworks)
- Font Awesome

## 📁 Project Structure
```
assignment-7-what-s-for-dinner/
├── index.html
├── css/
│   ├── all.min.css          # Font Awesome
│   ├── bootstrap.min.css    # Bootstrap
│   ├── media.css            # Responsive styles
│   └── style.css            # Main styles
├── js/
│   ├── boot5/
│   │   └── bootstrap.bundle.min.js
│   ├── all.min.js           # Font Awesome
│   ├── bootstrap.bundle.min.js
│   └── index.js             # Meals data + app logic
├── image/                   # Recipe images
├── webfonts/                # Font Awesome fonts
└── README.md
```

## ⚙️ How It Works
1. All recipes are stored in a `meals` array of objects (name, description, image, rating, times, ingredients, instructions, nutrition, tips).
2. `displayMeal(meal)` fills the page elements by their `id` and builds the ingredients, instructions, and tips lists using `for` loops and template literals.
3. `displayRandomMeal()` picks a random index that is different from the previous one, then calls `displayMeal()`.
4. The extended-time alert appears when `parseInt(prepTime) + parseInt(cookTime) > 45`.

## 🚀 Getting Started

```bash
git clone https://github.com/BassantHassan-14/assignment-7-what-s-for-dinner.git
cd assignment-7-what-s-for-dinner
```

Open the project with **Live Server** (recommended) or any local server.

> Bootstrap 6's JS is an ES module, so the page should be served through a local server instead of opening the file directly.

## 🧠 What I Learned
- Working with arrays of objects and nested data
- DOM manipulation with `getElementById` and `innerHTML`
- Generating HTML dynamically with loops and template literals
- Random selection without repeating the previous result
- Building responsive layouts and a mobile navigation menu with Bootstrap and media queries

## 👩‍💻 Author

**Bassant Hassan**
[GitHub](https://github.com/BassantHassan-14)
