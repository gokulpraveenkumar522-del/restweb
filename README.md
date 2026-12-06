# Ex.05 Complex Problem: Restaurant Website
## Date:27.11.2026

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
Publish the website in Localhost.

## PROGRAM:
```
home.html

<!DOCTYPE html>
<html>
<head>
    <title>Saveetha - Home</title>
    <link rel="stylesheet" href="home.css">
</head>
<body>

    <nav>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>

    <h1>Saveetha</h1>

    <h2>The taste of France!</h2>

    <p class="quote">
        "Where every bite feels like home in France."
    </p>

    <p class="description">
        A cozy French bistro that brings authentic dishes,
        wood-fired pizzas, and rich sauces straight from
        traditional French recipes.
    </p>

    <div class="images">
        <img src="res.jpg">
        <img src="res.jpg">
    </div>

    <footer>
        © S.P Gokul- (26019369)
    </footer>

</body>
</html>

home.css 

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background-color:purple;
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}

nav {
    display: flex;
    justify-content: space-evenly;
    background-color: aliceblue;
    padding: 15px;
    width: 38%;
    margin-left: auto;
    margin-right: 20px;
    margin-top: 20px;
}

nav a {
    color: #54335c;
    font-size: 16px;
    font-weight: bold;
}

h1 {
    color: paleturquoise;
    font-size: 90px;
    margin: 20px;
}

h2 {
    color: Red;
    font-size: 40px;
    margin: 25px;
}

.quote {
    color: blue;
    text-align: center;
    font-size: 23px;
    font-style: italic;
    margin: 20px;
}

.description {
    color: yellow;
    text-align: center;
    font-size: 22px;
    margin: 25px;
}

.images {
    display: flex;
    justify-content: space-around;
    margin: 25px 8%;
    gap: 30px;
}

.images img {
    width: 48%;
    height: 300px;
    object-fit: cover;
}

footer {
    background-color: purple;
    text-align: center;
    padding: 10px;
    margin-top: 40px;
}

menu.html

<html>
<head>
    <title>Saveetha RESTURANT</title>
    <link href="menu.css" rel="stylesheet">
</head>

<body>
    
    <nav>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>
        

    <h1>MENU</h1>

    <div class="parent-card">

        <div class="card">
            <div class="card-child1">
                <img src="briyani.jpg">
            </div>
            <div class="card-child2">
                <h3>Briyani</h3>
                <p>Rs. 180</p>
            </div>
        </div>

        <div class="card">
            <div class="card-child1">
                <img src="burger.jpg">
            </div>
            <div class="card-child2">
                <h3>Burger</h3>
                <p>Rs. 90</p>
            </div>
        </div>

        <div class="card">
            <div class="card-child1">
                <img src="curd rice.jpg">
            </div>
            <div class="card-child2">
                <h3>Curd rice</h3>
                <p>Rs. 80</p>
            </div>
        </div>

        <div class="card">
            <div class="card-child1">
                <img src="pep.jpg">
            </div>
            <div class="card-child2">
                <h3>Pepsi</h3>
                <p>Rs.60</p>
            </div>
        </div>

        <div class="card">
            <div class="card-child1">
                <img src="milshake.jpg">
            </div>
            <div class="card-child2">
                <h3>Milk  shake</h3>
                <p>Rs. 120</p>
            </div>
        </div>

        <div class="card">
            <div class="card-child1">
                <img src="parotta.jpg">
            </div>
            <div class="card-child2">
                <h3>Parotta</h3>
                <p>Rs. 40</p>
            </div>
        </div>

        <div class="card">
            <div class="card-child1">
                <img src="naan.jpg">
            </div>
            <div class="card-child2">
                <h3>Naan</h3>
                <p>Rs. 70</p>
            </div>
        </div>

        <div class="card">
            <div class="card-child1">
                <img src="chicken65.jpg">
            </div>
            <div class="card-child2">
                <h3>chicken65</h3>
                <p>Rs. 150</p>
            </div>
        </div>

    </div>

    <footer>
         Web Designed & Developed by S.P.Gokul
    </footer>

</body>
</html>

menu.css

.{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}



body {
    margin: 0;
    
    background-color: Purple;
    background-size: cover;
    background-position: center;
    
    font-family: Georgia, serif;
}




nav {
    display: flex;
    justify-content: space-around;
    gap: 60px;
    background-color: aliceblue;
    border: 2px solid black;
    padding: 15px 30px;
}

nav a {
    color: pink;
    font-size: 16px;
    font-weight: bold;
}


h1 {
    color: Blue;
    font-size: 80px;
    padding: 20px;
    margin: 0;
}


.parent-card {
    display: flex;
    flex-direction: row;
    justify-content: center;
    
    gap: 10px;
    padding: 20px;
}
.card {
    display: flex;
    flex-direction: column;
    width: 12%;
    background-color: silver;
    
    padding: 12px;
    text-align: center;
    
}


.card-child1 {
    width: 100%;
    height: 180px;
}
.card-child1 img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 10px;
}


.card-child2 {
    text-align: center;
}

.card-child2 h3 {
    font-size: 18px;
    color: black;
}

.card-child2 p {
    font-size: 15px;
    color: black;
}


footer {
    background-color: yellow;
    position: fixed;
    text-align: center;
    padding: 10px;
    width: 100%;
    bottom: 0;
    left: 0;
}
a{
    text-decoration: none;
}

admin.html

<!DOCTYPE html>
<html>
<head>
    <title>Bella Cucina - Admin</title>
    <link rel="stylesheet" href="admin.css">
</head>
<body>

    <nav>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>

    <h1>ADMINISTRATION TEAM</h1>

    <div class="admin-container">

        <div class="admin-card">
            <img src="Screenshot 2026-12-06 160324.png">
            <h2>S.P.Gokul</h2>
            <p>CEO</p>
        </div>

        <div class="admin-card">
            <img src="Dhoni.jpg">
            <h2>Dhoni</h2>
            <p>Marketing Manager</p>
        </div>

        <div class="admin-card">
            <img src="Vijay.jpg">
            <h2>Vijay</h2>
            <p>Operations Manager</p>
        </div>

        <div class="admin-card">
            <img src="sai.jpg">
            <h2>Sai Abiyankar</h2>
            <p>HR Manager</p>
        </div>

        <div class="admin-card">
            <img src="Hardik.jpg">
            <h2>Hardik</h2>
            <p>Executive Chef</p>
        </div>

        <div class="admin-card">
            <img src="Samantha.jpg">
            <h2>Samantha</h2>
            <p>Customer Service Manager</p>
        </div>

    </div>

    <footer>
        © S.P.Gokul - (26019369))
    </footer>

</body>
</html>

admin.css

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background-color: purple;
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}

nav {
    display: flex;
    justify-content: space-evenly;
    background-color: aliceblue;
    padding: 15px;
    width: 38%;
    margin-left: auto;
    margin-right: 20px;
    margin-top: 20px;
}

nav a {
    color: #54335c;
    font-size: 16px;
    font-weight: bold;
}

h1 {
    color: Blue;
    font-size: 70px;
    text-align: center;
    margin: 25px;
}

.admin-container {
    display: flex;
    justify-content: space-around;
    gap: 10px;
    margin: 80px 20px;
}

.admin-card {
    background-color: Silver;
    width: 17%;
    padding: 20px;
    text-align: center;
    border-radius: 12px;
}

.admin-card img {
    width: 100%;
    height: 220px;
    object-fit: cover;
    border-radius: 50%;
}

.admin-card h2 {
    font-size: 21px;
    margin: 15px 0;
}

.admin-card p {
    font-size: 16px;
}

footer {
    background-color: Brown;
    text-align: center;
    position: fixed;
    width: 100%;
    bottom: 0;
}
a{
    text-decoration: none;
}

contact.html

<!DOCTYPE html>
<html>
<head>
    <title>Saveetha - Contact</title>
    <link rel="stylesheet" href="contact.css">
</head>
<body>

    <nav>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>

    <h1>CONTACT</h1>

    <div class="contact-details">

        <h2>Visit us at:</h2>

        <p>
            Saveetha<br>
            123, saveetha Street,<br>
            Thandalam,chennai<br>
            India
        </p>

        <h2>Phone:</h2>

        <p>+91 9342420344</p>

        <h2>Email ID:</h2>

        <p>saveetha123@gmail.com</p>

    </div>

    <footer>
        © S.P.Gokul - (26019369)
    </footer>

</body>
</html>

contact.css

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background-color: Purple;
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}

nav {
    display: flex;
    justify-content: space-evenly;
    background-color: aliceblue;
    padding: 15px;
    width: 38%;
    margin-left: auto;
    margin-right: 20px;
    margin-top: 20px;
}

nav a {
    color: #54335c;
    font-size: 16px;
    font-weight: bold;
}

h1 {
    color: Blue;
    font-size: 90px;
    margin: 20px;
}

.contact-details {
    color: Red;
    margin: 50px 80px;
}

.contact-details h2 {
    font-size: 28px;
    margin-top: 45px;
    margin-bottom: 20px;
}

.contact-details p {
    font-size: 16px;
    line-height: 22px;
}

footer {
    background-color: ;Brown
    text-align: center;
    padding: 10px;
    margin-top: 40px;
}
a{
    text-decoration: none;
}

```
## OUTPUT:
![alt text](<Screenshot (22).png>)
![alt text](<Screenshot (23).png>)
![alt text](<Screenshot (25).png>)
![alt text](<Screenshot (26).png>)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
