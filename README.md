# beauty-bloom
sitio web de beauty bloom// brilla a tu manera
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Beauty Bloom - Brilla a tu manera</title>

<style>
body{
margin:0;
font-family:Arial, sans-serif;
background:#fff0f5;
color:#333;
}

header{
background:linear-gradient(90deg,#ff69b4,#ff1493);
color:white;
text-align:center;
padding:60px 20px;
}

.logo{
width:140px;
height:140px;
border:2px dashed white;
margin:auto;
border-radius:25px;
display:flex;
align-items:center;
justify-content:center;
margin-bottom:20px;
}

.container{
padding:40px 20px;
max-width:1200px;
margin:auto;
}

.products{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:25px;
}

.card{
background:white;
border-radius:20px;
overflow:hidden;
box-shadow:0 5px 15px rgba(0,0,0,0.1);
}

.card img{
width:100%;
height:250px;
object-fit:cover;
}

.card-content{
padding:20px;
}

button{
background:#ff1493;
color:white;
border:none;
padding:12px;
width:100%;
border-radius:12px;
font-size:16px;
cursor:pointer;
}

.checkout{
background:white;
padding:30px;
border-radius:25px;
margin-top:50px;
}

input, select{
width:100%;
padding:12px;
margin-top:10px;
margin-bottom:20px;
border-radius:10px;
border:1px solid #ccc;
}

.footer{
background:#ff1493;
color:white;
text-align:center;
padding:30px;
margin-top:50px;
}
</style>
</head>

<body>

<header>
<div class="logo">
Tu logo acá
</div>

<h1>MB Beauty Bloom</h1>
<h2>Brilla a tu manera ✨</h2>

<p>
Emprendimiento de maquillaje de Posadas, Misiones.
</p>
</header>

<div class="container">

<h2>Nuestros productos</h2>

<div class="products">

<div class="card">
<img src="https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?q=80&w=1200&auto=format&fit=crop">

<div class="card-content">
<h3>Combo Glow Up</h3>
<p>$25.000</p>
<button>Agregar al carrito</button>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1586495777744-4413f21062fa?q=80&w=1200&auto=format&fit=crop">

<div class="card-content">
<h3>Labial Matte Pink</h3>
<p>$8.500</p>
<button>Agregar al carrito</button>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1512496015851-a90fb38ba796?q=80&w=1200&auto=format&fit=crop">

<div class="card-content">
<h3>Paleta Bloom</h3>
<p>$18.000</p>
<button>Agregar al carrito</button>
</div>
</div>

</div>

<div class="checkout">

<h2>Finalizar compra</h2>

<input type="text" placeholder="Nombre completo">

<input type="email" placeholder="Correo electrónico">

<select>
<option>Seleccioná tu provincia</option>
<option>Misiones</option>
<option>Córdoba</option>
<option>Buenos Aires</option>
<option>Santa Fe</option>
</select>

<h3>Método de pago</h3>

<p>
✔ Transferencia / Mercado Pago para toda Argentina. 
</p>

<p>
✔ Pago en efectivo contra entrega SOLO para Misiones.
</p>

<button>Pagar ahora</button>

</div>

</div>

<div class="footer">
<h2>Beauty Bloom</h2>
<p>Brilla a tu manera ✨</p>
</div>

</body>
</html>
