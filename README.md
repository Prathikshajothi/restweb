# Ex.05 Complex Problem: Restaurant Website
## Date:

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
<html>
    <head>
        <title>Home</title>
        <style>
            body {
                background-color:red;
                font-family: Georgia, serif;
                color: white;
            }
            .nav {
                background-color: white;
                border: 1px solid black;
                padding: 12px 25px;
                float: right;
                margin: 20px;
            }
            .nav a {
                margin: 0 25px;
                font-family: Arial, sans-serif;
                font-size: 13px;
                color: darkgreen;
            }
            h1 {
                clear: both;
                color:darkcyan;
                font-family: Arial, sans-serif;
                font-size: 62px;
                margin-left: 25px;
                margin-bottom: 5px;
            }
            .subtitle {
                font-size: 32px;
                margin-left: 25px;
                margin-top: 0;
                margin-bottom: 20px;
            }
            .quote {
                text-align: center;
                font-style: italic;
                font-size: 16px;
                margin-bottom: 15px;
            }
            .desc {
                text-align: center;
                font-size: 16px;
                margin-bottom: 25px;
            }
            table {
                width: 85%;
                margin: auto;
            }
            td {
                text-align: center;
                padding: 10px;
            }
            td img {
                width: 92%;
                height: 240px;
                border: 1px solid maroon;
            }
            .footer {
                background-color: red;
                color: black;
                text-align: center;
                padding: 5px;
                margin-top: 25px;
                font-size: 13px;
            }
        </style>
    </head>
    <body>

        <div class="nav">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </div>

        <h1>JP Restaurant</h1>
        <p class="subtitle">Good Taste, Great Memories</p>

        <p class="quote">"Taste the love in every bite."</p>
        <p class="desc">A family restaurant that brings international cuisine.</p>

        <table>
            <tr>
                <td><img src="restaurant 2.jpg"></td>
                <td><img src="restaurant1.jpg"></td>
            </tr>
        </table>

        <div class="footer">
            J Prathiksha(26015225)
        </div>

    </body>
</html>

menu.html

<html>
    <head>
        <title>Menu</title>
        <style>
            body {
                background-color:lightcoral;
                font-family: Georgia, serif;
            }
            .nav {
                background-color: white;
                border: 1px solid black;
                padding: 12px 25px;
                float: right;
                margin: 20px;
            }
            .nav a {
                margin: 0 25px;
                font-family: Arial, sans-serif;
                font-size: 13px;
                color: darkred;
            }
            h1 {
                clear: both;
                color: cyan;
                font-family: Arial, sans-serif;
                font-size: 55px;
                margin-left: 20px;
                margin-bottom: 20px;
            }
            table {
                width: 98%;
                margin: auto;
                border-spacing: 12px;
            }
            td {
                background-color: yellowgreen;
                border-radius: 10px;
                text-align: center;
                padding: 12px;
                width: 12.5%;
            }
            td img {
                width: 100%;
                height: 150px;
                border-radius: 8px;
            }
            .footer {
                background-color: lightwhite;
                text-align: center;
                padding: 5px;
                margin-top: 30px;
                font-size: 13px;
            }
        </style>
    </head>
    <body>

        <div class="nav">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </div>

        <h1>MENU</h1>

        <table>
            <tr>
                <td>
                    <img src="biriyani.jpg">
                    <h3> biriyani</h3>
                    <p>Rs.220</p>
                </td>
                <td>
                    <img src="pizza.jpg">
                    <h3>pizza</h3>
                    <p>Rs.100</p>
                </td>
                <td>
                    <img src="burger.jpg">
                    <h3>burger</h3>
                    <p>Rs.90</p>
                </td>
                <td>
                    <img src="jp restaurant.jpg">
                    <h3>sandwitch</h3>
                    <p>Rs.70</p>
                </td>
                <td>
                    <img src="rasamalai.jpg">
                    <h3>rasamalai</h3>
                    <p>Rs.80</p>
                </td>
                <td>
                    <img src="falooda.jpg">
                    <h3>falooda</h3>
                    <p>Rs.150</p>
                </td>
            </tr>
        </table>

        <div class="footer">
            J Prathiksha(26015225)
        </div>

    </body>
</html>

admin.html
<html>
    <head>
        <title>Admin</title>
        <style>
            body {
                background-color:lightslategray;
                font-family: Georgia, serif;
            }
            .nav {
                background-color: white;
                border: 1px solid black;
                padding: 12px 25px;
                float: right;
                margin: 20px;
            }
            .nav a {
                margin: 0 25px;
                font-family: Arial, sans-serif;
                font-size: 13px;
                color: violet;
            }
            h1 {
                clear: both;
                color: blue;
                font-family: Arial, sans-serif;
                font-size: 55px;
                margin-left: 20px;
                margin-bottom: 20px;
            }
            table {
                width: 98%;
                margin: auto;
                border-spacing: 12px;
            }
            td {
                background-color: lavender;
                border-radius: 10px;
                text-align: center;
                padding: 15px 10px;
                width: 16.6%;
            }
            td img {
                width: 165px;
                height: 165px;
                border-radius: 50%;
            }
            .footer {
                background-color: rebeccapurple;
                text-align: center;
                padding: 5px;
                margin-top: 30px;
                font-size: 13px;
            }
        </style>
    </head>
    <body>

        <div class="nav">
            <a href="homeapp.html">HOME</a>
            <a href="foodapp.html">MENU</a>
            <a href="adminapp.html">ADMIN</a>
            <a href="contactapp.html">CONTACT</a>
        </div>

        <h1>ADMIN TEAM</h1>

        <table>
            <tr>
                <td>
                    <img src="vikram.jpg">
                    <h3>vikram</h3>
                    <p>CEO</p>
                </td>
                <td>
                    <img src="jailer.jpg">
                    <h3>Tiger muthuvel pandian</h3>
                    <p>Marketing Manager</p>
                </td>
                <td>
                    <img src="ashok.jpg">
                    <h3>Ashok kumar</h3>
                    <p>Operations Manager</p>
                </td>
                <td>
                    <img src="JD.jpg">
                    <h3>John durairaj</h3>
                    <p>HR Manager</p>
                </td>
                <td>
                    <img src="raju bhai.jpg">
                    <h3>Raju bhai</h3>
                    <p>Executive Chef</p>
                </td>
                <td>
                    <img src="VIJAY.jpg">
                    <h3>vijay govind</h3>
                    <p>Customer Service Manager</p>
                </td>
            </tr>
        </table>

        <div class="footer">
            J Prathiksha(26015225)
        </div>

    </body>
</html>

contact.html

<html>
    <head>
        <title>Contact</title>
        <style>
            body {
                background:blueviolet;
                font-family: Georgia, serif;
                color:lavender;
            }
            .nav {
                background-color: white;
                border: 1px solid black;
                padding: 12px 25px;
                float: right;
                margin: 20px;
            }
            .nav a {
                margin: 0 25px;
                font-family: Arial, sans-serif;
                font-size: 13px;
                color: darkolivegreen;
            }
            h1 {
                clear: both;
                color: limegreen;
                font-family: Arial, sans-serif;
                font-size: 55px;
                margin-left: 25px;
                margin-bottom: 30px;
            }
            .info {
                margin-left: 45px;
            }
            .info h2 {
                font-size: 22px;
                margin-bottom: 10px;
            }
            .info p {
                font-size: 14px;
                line-height: 1.5;
                margin-bottom: 30px;
            }
            .footer {
                background-color: blueviolet;
                color: black;
                text-align: center;
                padding: 5px;
                margin-top: 80px;
                font-size: 13px;
            }
        </style>
    </head>
    <body>

        <div class="nav">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </div>

        <h1>CONTACT DETAILS</h1>

        <div class="info">
            <h2>Visit us at:</h2>
            <p>
                JP Restaurant<br>
                39/19 indra nagar,<br>
                virumgambakkam<br>
                chennai 600092       </p>

            <h2>Phone:</h2>
            <p> 9150854694</p>

            <h2>Email ID:</h2>
            <p>jprestaurant135@gmail.com</p>
        </div>

        <div class="footer">
            J Prathiksha(26015225)
        </div>

    </body>
</html>
```


## OUTPUT:
![alt text](<Screenshot (84)-1.png>)
![alt text](<Screenshot (85).png>)
![alt text](<Screenshot (83).png>)
![alt text](<Screenshot (82).png>)
![alt text](<Screenshot (86).png>)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
