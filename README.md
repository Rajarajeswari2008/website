# Ex.05 Restaurant Website
# Date: 10/12/2026
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
```
style.css

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Arial, sans-serif;
}

body {
    background-color: #fffaf0;
    color: #333;
    line-height: 1.6;
}

header {
    background-color: #173f35;
    padding: 18px 7%;
}

.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 15px;
}

.logo {
    color: #e5bd65;
    font-size: 30px;
    font-weight: bold;
}

.nav-links {
    display: flex;
    list-style: none;
    gap: 25px;
    flex-wrap: wrap;
}

.nav-links a {
    text-decoration: none;
    color: white;
    font-size: 16px;
    transition: 0.3s;
}

.nav-links a:hover {
    color: #e5bd65;
}

.hero {
    min-height: 500px;
    background:
        linear-gradient(rgba(0,0,0,0.45), rgba(0,0,0,0.45)),
        url("https://images.pexels.com/photos/1517248135467/pexels-photo-1517248135467.jpeg");
    background-position: center;
    background-size: cover;
    background-repeat: no-repeat;

    display: flex;
    justify-content: center;
    align-items: center;

    text-align: center;
    padding: 40px 20px;

}

.hero-content {
    max-width: 750px;
    color: white;
}

.hero-content h2 {
    font-size: 48px;
    color: #e5bd65;
    margin-bottom: 20px;
}

.hero-content p {
    font-size: 18px;
    margin-bottom: 30px;
}

.btn {
    display: inline-block;
    background-color: #c69b3c;
    color: #173f35;
    padding: 12px 25px;
    border: none;
    border-radius: 5px;
    text-decoration: none;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
    transition: 0.3s;
}

.btn:hover {
    background-color: #173f35;
    color: white;
}

.about {
    text-align: center;
    padding: 60px 10%;
}

.about h2,
.specialities h2,
.page-heading h2 {
    color: #173f35;
    font-size: 32px;
    margin-bottom: 15px;
}

.about p {
    max-width: 850px;
    margin: auto;
    font-size: 17px;
}

.page-heading {
    text-align: center;
    padding: 50px 20px;
    background-color: #eee5d2;
}

.page-heading p {
    color: #666;
    font-size: 17px;
}

.specialities,
.menu-section,
.team-section {
    padding: 50px 7%;
    text-align: center;
}

.food-container,
.team-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
    margin-top: 30px;
}

.food-card,
.team-card {
    background-color: white;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 4px 12px rgba(0,0,0,0.12);
    transition: transform 0.3s;
    padding-bottom: 20px;
}

.food-card:hover,
.team-card:hover {
    transform: translateY(-7px);
}

.food-card img,
.team-card img {
    width: 100%;
    height: 220px;
    object-fit: cover;
}

.food-card h3,
.team-card h3 {
    color: #173f35;
    margin: 15px 10px 5px;
}

.food-card p,
.team-card p {
    color: #666;
    padding: 0 12px;
}

.food-card h4 {
    color: #c08e25;
    font-size: 20px;
    margin-top: 10px;
}

.contact-section {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 40px;
    padding: 50px 8%;
}

.contact-info,
.contact-form {
    background-color: white;
    padding: 30px;
    border-radius: 12px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

.contact-info h2,
.contact-form h2 {
    color: #173f35;
    margin-bottom: 20px;
}

.contact-info p {
    margin: 15px 0;
    overflow-wrap: anywhere;
}

.contact-form form {
    display: flex;
    flex-direction: column;
}

.contact-form label {
    margin-top: 12px;
    font-weight: bold;
}

.contact-form input,
.contact-form textarea {
    width: 100%;
    padding: 12px;
    margin-top: 7px;
    border: 1px solid #ccc;
    border-radius: 5px;
    font-size: 15px;
}

.contact-form textarea {
    resize: vertical;
}

.contact-form button {
    margin-top: 20px;
}

footer {
    background-color: #173f35;
    color: white;
    text-align: center;
    padding: 22px;
    margin-top: 30px;
}

footer p {
    margin: 5px;
}

@media (max-width: 900px) {
    .food-container,
    .team-container {
        grid-template-columns: repeat(2, 1fr);
    }

    .contact-section {
        grid-template-columns: 1fr;
    }
}

@media (max-width: 600px) {
    .navbar {
        flex-direction: column;
    }

    .nav-links {
        justify-content: center;
        gap: 15px;
    }

    .hero-content h2 {
        font-size: 34px;
    }

    .food-container,
    .team-container {
        grid-template-columns: 1fr;
    }

    .contact-section {
        padding: 25px 5%;
    }
}

```



```

administration.html

{% load static %}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Royal Spice | Administration</title>

    <link rel="stylesheet" href="{% static 'myapp/style.css' %}">
</head>
<body>

    <header>
        <nav class="navbar">
            <h1 class="logo">Royal Spice</h1>

            <ul class="nav-links">
                <li><a href="{% url 'home' %}">Home</a></li>
                <li><a href="{% url 'menu' %}">Menu</a></li>
                <li><a href="{% url 'administration' %}">Administration</a></li>
                <li><a href="{% url 'contact' %}">Contact</a></li>
            </ul>
        </nav>
    </header>

    <section class="page-heading">
        <h2>Our Administration</h2>
        <p>Meet the dedicated team behind Royal Spice</p>
    </section>

    <section class="team-section">

        <div class="team-container">

            <div class="team-card">
                <img src="https://images.unsplash.com/photo-1560250097-0b93528c311a"
                     alt="General Manager">
                <h3>Arun Kumar</h3>
                <p>General Manager</p>
            </div>

            <div class="team-card">
                <img src="https://images.unsplash.com/photo-1580489944761-15a19d654956"
                     alt="Operations Manager">
                <h3>Priya Sharma</h3>
                <p>Operations Manager</p>
            </div>

            <div class="team-card">
                <img src="https://images.unsplash.com/photo-1577219491135-ce391730fb2c"
                     alt="Head Chef">
                <h3>Rahul Dev</h3>
                <p>Head Chef</p>
            </div>

            <div class="team-card">
                <img src="https://images.unsplash.com/photo-1551836022-d5d88e9218df"
                     alt="HR Manager">
                <h3>Ananya Rao</h3>
                <p>HR Manager</p>
            </div>

            <div class="team-card">
                <img src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e"
                     alt="Finance Manager">
                <h3>Vikram Singh</h3>
                <p>Finance Manager</p>
            </div>

            <div class="team-card">
                <img src="https://images.unsplash.com/photo-1544005313-94ddf0286df2"
                     alt="Customer Relations Manager">
                <h3>Meera Nair</h3>
                <p>Customer Relations Manager</p>
            </div>

        </div>
    </section>

    <footer>
        <p>&copy; 2026 Royal Spice Restaurant. All Rights Reserved.</p>
        <p>Designed by RAJARAJESWARI S</p>
    </footer>

</body>
</html>
```

```
contact.html

contact.html

{% load static %}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Royal Spice | Contact</title>

    <link rel="stylesheet" href="{% static 'myapp/style.css' %}">
</head>
<body>

    <header>
        <nav class="navbar">
            <h1 class="logo">Royal Spice</h1>

            <ul class="nav-links">
                <li><a href="{% url 'home' %}">Home</a></li>
                <li><a href="{% url 'menu' %}">Menu</a></li>
                <li><a href="{% url 'administration' %}">Administration</a></li>
                <li><a href="{% url 'contact' %}">Contact</a></li>
            </ul>
        </nav>
    </header>

    <section class="page-heading">
        <h2>Contact Us</h2>
        <p>We would love to hear from you!</p>
    </section>

    <section class="contact-section">

        <div class="contact-info">
            <h2>Get In Touch</h2>

            <p><strong>Restaurant Name:</strong> Royal Spice</p>

            <p><strong>Address:</strong>
                12 Grand Spice Avenue, Anna Nagar,
                Chennai, Tamil Nadu 600040
            </p>

            <p><strong>Phone:</strong> +91 98765 43210</p>

            <p><strong>Email:</strong> hello@royalspice.example</p>

            <p><strong>Opening Hours:</strong> 11:00 AM – 10:30 PM</p>
        </div>

        <div class="contact-form">
            <h2>Send Us a Message</h2>

            <form method="POST">
                {% csrf_token %}

                <label for="name">Your Name</label>
                <input type="text" id="name" name="name"
                       placeholder="Enter your name" required>

                <label for="email">Your Email</label>
                <input type="email" id="email" name="email"
                       placeholder="Enter your email" required>

                <label for="subject">Subject</label>
                <input type="text" id="subject" name="subject"
                       placeholder="Enter subject" required>

                <label for="message">Message</label>
                <textarea id="message" name="message"
                          placeholder="Write your message"
                          rows="5" required></textarea>

                <button type="submit" class="btn">Send Message</button>
            </form>
        </div>

    </section>

    <footer>
        <p>&copy; 2026 Royal Spice Restaurant. All Rights Reserved.</p>
        <p>Designed by RAJARAJESWARI S</p>
    </footer>

</body>
</html>
```

```
menu.html

{% load static %}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Royal Spice | Menu</title>

    <link rel="stylesheet" href="{% static 'myapp/style.css' %}">
</head>
<body>

    <header>
        <nav class="navbar">
            <h1 class="logo">Royal Spice</h1>

            <ul class="nav-links">
                <li><a href="{% url 'home' %}">Home</a></li>
                <li><a href="{% url 'menu' %}">Menu</a></li>
                <li><a href="{% url 'administration' %}">Administration</a></li>
                <li><a href="{% url 'contact' %}">Contact</a></li>
            </ul>
        </nav>
    </header>

    <section class="page-heading">
        <h2>Our Delicious Menu</h2>
        <p>Discover the authentic taste of Royal Spice</p>
    </section>

    <section class="menu-section">

        <div class="food-container">

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1565557623262-b51c2513a641" alt="Chicken Biryani">
                <h3>Chicken Biryani</h3>
                <p>Traditional aromatic chicken biryani.</p>
                <h4>₹250</h4>
            </div>

        

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1603894584373-5ac82b2ae398" alt="Butter Chicken">
                <h3>Butter Chicken</h3>
                <p>Creamy tomato gravy with rich spices.</p>
                <h4>₹280</h4>
            </div>

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1567188040759-fb8a883dc6d8" alt="Paneer Butter Masala">
                <h3>Paneer Butter Masala</h3>
                <p>Soft paneer in creamy butter gravy.</p>
                <h4>₹220</h4>
            </div>

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1601050690597-df0568f70950" alt="Samosa">
                <h3>Samosa</h3>
                <p>Crispy pastry filled with spiced potatoes.</p>
                <h4>₹50</h4>
            </div>

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1626777552726-4a6b54c97e46" alt="Dosa">
                <h3>Masala Dosa</h3>
                <p>Crispy dosa with delicious potato filling.</p>
                <h4>₹100</h4>
            </div>

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1589302168068-964664d93dc0" alt="Veg Biryani">
                <h3>Veg Biryani</h3>
                <p>Flavourful rice cooked with fresh vegetables.</p>
                <h4>₹180</h4>
            </div>

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1604908176997-125f25cc6f3d" alt="Grilled Chicken">
                <h3>Grilled Chicken</h3>
                <p>Juicy chicken with aromatic seasoning.</p>
                <h4>₹300</h4>
            </div>

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1569718212165-3a8278d5f624" alt="Noodles">
                <h3>Veg Noodles</h3>
                <p>Stir-fried noodles with fresh vegetables.</p>
                <h4>₹150</h4>
            </div>

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1551024506-0bccd828d307" alt="Chocolate Dessert">
                <h3>Chocolate Dessert</h3>
                <p>A sweet treat to complete your meal.</p>
                <h4>₹120</h4>
            </div>

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1572490122747-3968b75cc699" alt="Milkshake">
                <h3>Milkshake</h3>
                <p>Refreshing and creamy milkshake.</p>
                <h4>₹100</h4>
            </div>

            <div class="food-card">
                <img src="https://images.unsplash.com/photo-1546173159-315724a31696" alt="Fresh Juice">
                <h3>Fresh Juice</h3>
                <p>Freshly prepared seasonal fruit juice.</p>
                <h4>₹80</h4>
            </div>

        </div>
    </section>

    <footer>
        <p>&copy; 2026 Royal Spice Restaurant. All Rights Reserved.</p>
        <p>Designed by RAJARAJESWARI S</p>
    </footer>

</body>
</html>
```
```
urls.py/myapp
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
    path('menu/', views.menu, name='menu'),
    path('administration/', views.administration, name='administration'),
    path('contact/', views.contact, name='contact'),
]
```
```
urls.py/myproject



from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('myapp.urls')),
]
```

```

views.py

from django.shortcuts import render

def home(request):
    return render(request, 'myapp/index.html')

def menu(request):
    return render(request, 'myapp/menu.html')

def administration(request):
    return render(request, 'myapp/administration.html')

def contact(request):
    return render(request, 'myapp/contact.html')
```
# OUTPUT:
![alt text](./image.png)
![alt text](./image-1.png)
![alt text](./image-2.png)
![alt text](./image-3.png)
# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
