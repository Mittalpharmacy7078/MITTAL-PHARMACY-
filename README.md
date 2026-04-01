<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mittal Pharmacy</title>

<style>
body {margin:0;font-family:Arial;background:#0f172a;color:white;}
header {background:#16a34a;padding:15px;text-align:center;}
section {padding:30px;text-align:center;}
.card {background:#1e293b;padding:20px;margin:15px auto;width:85%;border-radius:10px;}
input, textarea {width:80%;padding:10px;margin:8px;border-radius:5px;border:none;}
button {background:#16a34a;padding:12px;border:none;color:white;border-radius:5px;}
</style>
</head>

<body>

<header>
<h1>Mittal Pharmacy</h1>
<p>🚚 Free Home Delivery | 💊 All Medicines Available</p>
</header>

<section>
<div class="card">
<h2>Order Medicine</h2>

<input id="name" placeholder="Name"><br>
<input id="phone" placeholder="Phone"><br>
<textarea id="medicine" placeholder="Medicine"></textarea><br>
<textarea id="address" placeholder="Address"></textarea><br>

<button onclick="order()">Order on WhatsApp</button>
</div>
</section>

<script>
function order(){
let n=document.getElementById("name").value;
let p=document.getElementById("phone").value;
let m=document.getElementById("medicine").value;
let a=document.getElementById("address").value;

let msg=`Order:%0AName:${n}%0APhone:${p}%0AMedicine:${m}%0AAddress:${a}`;
window.open("https://wa.me/917078020831?text="+msg);
}
</script>

</body>
</html>
