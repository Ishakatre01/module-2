# module-2
<html>
<head>
<title>La Pasta Bella</title>
<style>
{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial;
}

body{
background:#f8f5f0;
color:#333;
}

header{
background:#c0392b;
color:white;
text-align:center;
padding:20px;
}

section{
width:90%;
margin:20px auto;
padding:20px;
background:white;
border-radius:10px;
box-shadow:0 0 10px gray;
}

h2{
color:#c0392b;
margin-bottom:15px;
}

img{
width:150px;
height:150px;
margin:5px;
border-radius:8px;
}

button{
background:#c0392b;
color:white;
border:none;
padding:8px 15px;
margin:5px;
border-radius:5px;
cursor:pointer;
}

input{
width:80%;
padding:10px;
margin:8px 0;
border:1px solid #ccc;
border-radius:5px;
}
</style>
</head>

<body>

<header>
<h1>La Pasta Bella</h1>
<p>Authentic Italian Experience</p>
</header>

<section>
<h2>Gallery</h2>
<img src="C:\Users\SURESH KATRE\Downloads\p1.jpeg">
<img src="C:\Users\SURESH KATRE\Downloads\p2.jpeg">
</section>

<section>
<h2>Menu</h2>

<button>All</button>
<button>Veg</button>
<button>Non-Veg</button>

<div class="card">Margherita Pizza - Rs 250</div>
<div class="card">Pasta Alfredo - Rs 300</div>
<div class="card">Chicken Pizza - Rs 350</div>
<div class="card">Spaghetti Meatballs - Rs 400</div>

</section>

<section>
<h2>Table Reservation</h2>

<form>
<input type="text" placeholder="Name"><br>
<input type="date"><br>
<input type="time"><br>
<input type="number" placeholder="Guests"><br>
<button type="submit">Reserve</button>
</form>

</section>

</body>
</html>
