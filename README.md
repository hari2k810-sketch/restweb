# Ex.07 Restaurant Website
## Date:2-12-2026
## Ref.no:26009013

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:
```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Latern House | Home</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header class="header">
    <div class="logo">🍽 THE LATERN HOUSE</div>
    <p>GOOD FOOD • GREAT MEMORIES</p>
</header>

<nav class="navbar">
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="administration.html">Administration</a>
    <a href="contact.html">Contact Us</a>
</nav>

<main class="container">

    <section class="hero">
        <h1>30% Off This Weekend</h1>
        <p>Enjoy delicious food, wonderful flavours and unforgettable
        moments with your family and friends.</p>
    </section>

    <section class="cards">

        <div class="card">
            <h2>Our New Menu</h2>
            <img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?w=700"
                 alt="Grilled food">
            <p>Explore our delicious collection of starters, main courses,
            desserts and refreshing drinks prepared with fresh ingredients.</p>
            <a href="menu.html">See our new menu</a>
        </div>

        <div class="card">
            <h2>Book a Table</h2>
            <img src="https://images.unsplash.com/photo-1512621776951-a57141f2eefd?w=700"
                 alt="Fresh restaurant food">
            <p>Plan your next dining experience at The Latern House.
            Enjoy delicious meals in a comfortable atmosphere.</p>
            <a href="contact.html">Book your table now</a>
        </div>

        <div class="card">
            <h2>Opening Hours</h2>
            <img src="https://images.unsplash.com/photo-1577219491135-ce391730fb2c?w=700"
                 alt="Chef preparing food">
            <p>Visit us and enjoy our freshly prepared dishes.
            We look forward to welcoming you.</p>
            <div class="hours">
                Mon - Fri: 10 AM - 10 PM<br>
                Saturday: 10 AM - 11 PM<br>
                Sunday: 11 AM - 9 PM
            </div>
        </div>

    </section>

</main>

<footer>
    Designed and Developed by <strong>HARIHARAN T</strong>
</footer>

</body>
</html>


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Latern House | Administration</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header class="header">
    <div class="logo">🍽 THE LATERN HOUSE</div>
    <p>MEET OUR TEAM</p>
</header>

<nav class="navbar">
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="administration.html">Administration</a>
    <a href="contact.html">Contact Us</a>
</nav>

<main class="container">
    <h1 class="page-title">Our Administration</h1>

    <section class="food-grid">

        <div class="food-card">
            <img src="person1.jpg" alt="Arun Kumar">
            <h3>Arun Kumar</h3>
            <p>Restaurant Manager</p>
        </div>

        <div class="food-card">
            <img src="person2.jpg" alt="Priya Sharma">
            <h3>Priya Sharma</h3>
            <p>Head Chef</p>
        </div>

        <div class="food-card">
            <img src="person3.jpg" alt="Rahul Das">
            <h3>Rahul Das</h3>
            <p>Assistant Chef</p>
        </div>

        <div class="food-card">
            <img src="person4.jpg" alt="Meena Raj">
            <h3>Meena Raj</h3>
            <p>Restaurant Supervisor</p>
        </div>

        <div class="food-card">
            <img src="person5.jpg" alt="Vikram Singh">
            <h3>Vikram Singh</h3>
            <p>Kitchen Manager</p>
        </div>

        <div class="food-card">
            <img src="person6.jpg" alt="Anjali Rao">
            <h3>Anjali Rao</h3>
            <p>Customer Relations Manager</p>
        </div>

    </section>
</main>

<footer>
    Designed and Developed by <strong>HARIHARAN T</strong>
</footer>

</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Latern House | Menu</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header class="header">
    <div class="logo">🍽 THE LATERN HOUSE</div>
    <p>OUR DELICIOUS MENU</p>
</header>

<nav class="navbar">
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="administration.html">Administration</a>
    <a href="contact.html">Contact Us</a>
</nav>

<main class="container">
    <h1 class="page-title">Our Food Menu</h1>

    <section class="food-grid">

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=500" alt="Burger">
            <h3>Classic Burger</h3><p>₹180</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?w=500" alt="Cheese Pizza">
            <h3>Cheese Pizza</h3>
            <p>₹250</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1473093295043-cdd812d0e601?w=500" alt="Italian Pasta">
            <h3>Italian Pasta</h3>
            <p>₹220</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1546069901-ba9599a7e63c?w=500" alt="Salad">
            <h3>Fresh Vegetable Salad</h3>
            <p>₹150</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=500" alt="Pizza">
            <h3>Margherita Pizza</h3>
            <p>₹230</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?w=500" alt="Grilled Chicken">
            <h3>Grilled Chicken</h3>
            <p>₹320</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1569718212165-3a8278d5f624?w=500" alt="Noodles">
            <h3>Veg Noodles</h3>
            <p>₹160</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1603133872878-684f208fb84b?w=500" alt="Fried Rice">
            <h3>Special Fried Rice</h3>
            <p>₹190</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1551024506-0bccd828d307?w=500" alt="Donuts">
            <h3>Chocolate Donut</h3>
            <p>₹90</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1578985545062-69928b1d9587?w=500" alt="Cake">
            <h3>Chocolate Cake</h3>
            <p>₹130</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1497034825429-c343d7c6a68f?w=500" alt="Ice Cream">
            <h3>Ice Cream</h3>
            <p>₹80</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1546173159-315724a31696?w=500" alt="Juice">
            <h3>Fresh Fruit Juice</h3>
            <p>₹100</p>
        </div>

    </section>
</main>

<footer>
    Designed and Developed by <strong>HARIHARAN T</strong>
</footer>

</body>
</html>


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Latern House | Contact</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header class="header">
    <div class="logo">🍽 THE LATERN HOUSE</div>
    <p>WE WOULD LOVE TO HEAR FROM YOU</p>
</header>

<nav class="navbar">
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="administration.html">Administration</a>
    <a href="contact.html">Contact Us</a>
</nav>

<main class="container">
    <h1 class="page-title">Contact Us</h1>

    <section class="contact-box">
        <h2>Visit The Latern House</h2>

        <p><strong>Address:</strong> 25, Main Road, Chennai, Tamil Nadu, India</p>
        <p><strong>Phone:</strong> +91 98765 43210</p>
        <p><strong>Email:</strong> laternhouse@example.com</p>

        <h2>Opening Hours</h2>
        <p>Monday - Friday: 10 AM - 10 PM</p>
        <p>Saturday: 10 AM - 11 PM</p>
        <p>Sunday: 11 AM - 9 PM</p>

        <h2>Send Us a Message</h2>

        <form class="contact-form" action="mailto:laternhouse@example.com"
              method="post" enctype="text/plain">
            <label>Your Name</label>
            <input type="text" name="name" placeholder="Enter your name" required>

            <label>Your Email</label>
            <input type="email" name="email" placeholder="Enter your email" required>

            <label>Your Message</label>
            <textarea name="message" rows="5"
                      placeholder="Write your message" required></textarea>

            <button type="submit">Send Message</button>
        </form>
    </section>
</main>

<footer>
    Designed and Developed by <strong>HARIHARAN T</strong>
</footer>

</body>
</html>


* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Georgia, serif;
    background-color: #f3f0e8;
    color: #29251f;
}

/* Header */

.header {
    text-align: center;
    padding: 35px 10px;
    color: #173b32;
}

.logo {
    font-size: 38px;
    font-weight: bold;
    letter-spacing: 4px;
}

.header p {
    margin-top: 8px;
    letter-spacing: 3px;
    font-size: 13px;
}

/* Navigation */

.navbar {
    background-color: #173b32;
    margin: 0 5%;
    padding: 18px;
    border-radius: 15px;
    display: flex;
    justify-content: space-around;
    flex-wrap: wrap;
    gap: 15px;
}

.navbar a {
    color: white;
    text-decoration: none;
    font-size: 19px;
    font-weight: bold;
}

.navbar a:hover {
    color: #e3b45b;
}

/* Main container */

.container {
    width: 90%;
    margin: 35px auto;
}

/* Home banner */

.hero {
    background:
        linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)),
        url("images/restaurant.jpg");
    background-size: cover;
    background-position: center;
    min-height: 245px;
    border-radius: 20px;
    padding: 40px 25px;
    color: white;
    display: flex;
    flex-direction: column;
    justify-content: center;
}

.hero h1 {
    font-size: 38px;
    margin-bottom: 20px;
}

.hero p {
    font-size: 17px;
    max-width: 850px;
    line-height: 1.7;
}

/* Home cards */

.cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
    margin-top: 35px;
}

.card {
    background-color: #f2e2ca;
    padding: 25px;
    border-radius: 20px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.08);
}

.card h2 {
    margin-bottom: 25px;
    color: #173b32;
}

.card img {
    width: 100%;
    height: 220px;
    object-fit: cover;
    margin-bottom: 20px;
}

.card p {
    line-height: 1.7;
    margin-bottom: 20px;
}

.card a {
    color: #173b32;
    font-weight: bold;
}

.hours {
    line-height: 2;
    text-align: center;
}

/* Page headings */

.page-title {
    text-align: center;
    color: #173b32;
    margin: 35px 0;
    font-size: 32px;
}

/* Food and administration cards */

.food-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
}

.food-card {
    background-color: #f2e2ca;
    padding: 18px;
    text-align: center;
    border-radius: 15px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.08);
}

.food-card img {
    width: 100%;
    height: 220px;
    object-fit: cover;
    border-radius: 10px;
}

.food-card h3 {
    color: #173b32;
    margin: 15px 0 8px;
}

.food-card p {
    font-weight: bold;
    color: #9a6a21;
    margin-bottom: 8px;
}

/* Contact page */

.contact-box {
    max-width: 750px;
    margin: auto;
    background-color: #f2e2ca;
    padding: 35px;
    border-radius: 18px;
    line-height: 2;
}

.contact-box h2 {
    color: #173b32;
    margin: 20px 0 10px;
}

.contact-form {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin-top: 20px;
}

.contact-form input,
.contact-form textarea {
    width: 100%;
    padding: 12px;
    border: 1px solid #aaa;
    border-radius: 7px;
    font-family: Georgia, serif;
    font-size: 15px;
}

.contact-form button {
    padding: 13px;
    background-color: #173b32;
    color: white;
    border: none;
    border-radius: 7px;
    font-size: 16px;
    cursor: pointer;
}

.contact-form button:hover {
    background-color: #b68a42;
}

/* Footer */

footer {
    text-align: center;
    padding: 35px 10px;
    color: #173b32;
    margin-top: 30px;
}

footer strong {
    color: #a23d32;
}

/* Responsive design */

@media (max-width: 850px) {
    .cards,
    .food-grid {
        grid-template-columns: repeat(2, 1fr);
    }

    .logo {
        font-size: 27px;
    }
}

@media (max-width: 550px) {
    .cards,
    .food-grid {
        grid-template-columns: 1fr;
    }

    .navbar {
        flex-direction: column;
        align-items: center;
    }

    .hero h1 {
        font-size: 28px;
    }
}

```

## OUTPUT:
![alt text](<picture 1.png>)
![alt text](<picture 2.png>)
![alt text](<picture 3.png>)
![alt text](<picture 4.png>)
![alt text](<picture 5.png>)
![alt text](<picture 6.png>)
![alt text](<picture 7.png>)


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
