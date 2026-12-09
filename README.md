# REstrauntApp
AIM :

To design a website for a Restaurant of your choice.

Submission:

Mention the GitHub Repo URL, Website URL in the submission text and attach the lab report pdf.

Note:  

Create a website with a minimum of four menus and add the following additional information

1) Home page must be exactly like the sample page given below.

2) Display at least twelve food items on the MENU page.

3) Add six people with photos and designations on the ADMINISTRATION page.

4) Add contact address with phone and e-mail on the CONTACT US page.

5) Change the banner image and color scheme.

6) Mention your name in the footer.

7) Choose the appropriate color scheme and mention it in the report.

8) External library/frameworks are not allowed, Write your own HTML and CSS.

program:
```<!DOCTYPE html>
<html>
<head>
    <title>Royal Food Restaurant</title>
    <style>
        body {
            font-family: Arial;
            background-color: #fff3e0;
            margin: 0;
            text-align: center;
        }

        header {
            background-color: #4e260e;
            color: white;
            padding: 25px;
        }

        h1 {
            font-size: 35px;
        }

        .menu {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 20px;
            padding: 25px;
        }

        .card {
            background-color: white;
            width: 230px;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 4px 10px gray;
            padding-bottom: 15px;
        }

        .card img {
            width: 100%;
            height: 160px;
            object-fit: cover;
        }

        .card h3 {
            color: brown;
        }

        .price {
            color: green;
            font-weight: bold;
            font-size: 20px;
        }

        button {
            background-color: #4e260e;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 20px;
            cursor: pointer;
        }

        footer {
            background-color: #4e260e;
            color: white;
            padding: 15px;
        }
    </style>
</head>

<body>

<header>
    <h1>🍽️ ROYAL FOOD COURT</h1>
    <p>Delicious Food, Happy Mood!</p>
    <h2>OUR SPECIAL MENU</h2>
</header>

<h2>⭐ Special Dishes ⭐</h2>

<div class="menu">

    <div class="card">
        <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=500">
        <h3>Chicken Burger</h3>
        <p>Delicious crispy burger</p>
        <p class="price">₹150</p>
        <button>Order Now</button>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1563379091339-03246963d51a?w=500">
        <h3>Chicken Biryani</h3>
        <p>Traditional spicy biryani</p>
        <p class="price">₹200</p>
        <button>Order Now</button>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1569718212165-3a8278d5f624?w=500">
        <h3>Noodles</h3>
        <p>Hot and tasty noodles</p>
        <p class="price">₹120</p>
        <button>Order Now</button>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1579751626657-72bc17010498?w=500">
        <h3>Pizza</h3>
        <p>Cheesy delicious pizza</p>
        <p class="price">₹250</p>
        <button>Order Now</button>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1572490122747-3968b75cc699?w=500">
        <h3>Milkshake</h3>
        <p>Chilled chocolate shake</p>
        <p class="price">₹100</p>
        <button>Order Now</button>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1622597467836-f3285f2131b8?w=500">
        <h3>Fresh Juice</h3>
        <p>Fresh and healthy juice</p>
        <p class="price">₹80</p>
        <button>Order Now</button>
    </div>

</div>

<footer>
    <h3>Thank You! Visit Again ❤️</h3>
    <p>Contact: 9876543210</p>
    <p>© 2026 Royal Food Court</p>
</footer>

</body>
</html>
```
output:
![alt text](<Screenshot 2026-12-09 182413.png>)

Result:
  The program for creating slot Restraunt using html tags is executed successfully.
