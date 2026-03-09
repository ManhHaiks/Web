<!DOCTYPE html>
<html lang="vi">
<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Nhà Đất Hà Nội | Mạnh Hải</title>

<meta name="description" content="Website mua bán nhà đất Hà Nội. Tìm nhà Cầu Giấy, Hà Đông, Hoài Đức, Tây Hồ.">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial;
}

body{
background:#f5f5f5;
}

header{
background:#0f172a;
color:white;
padding:15px 8%;
display:flex;
justify-content:space-between;
}

header h1{
color:#38bdf8;
}

nav a{
color:white;
margin-left:20px;
text-decoration:none;
}

.hero{
background:#1e293b;
color:white;
padding:80px 8%;
text-align:center;
}

.search-box input{
padding:12px;
width:220px;
margin:5px;
}

.search-box button{
padding:12px 20px;
background:#38bdf8;
border:none;
}

section{
padding:60px 8%;
}

.grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
}

.card{
background:white;
border-radius:10px;
overflow:hidden;
box-shadow:0 3px 10px rgba(0,0,0,0.1);
}

.card img{
width:100%;
height:180px;
object-fit:cover;
}

.card-body{
padding:15px;
}

.price{
color:red;
font-weight:bold;
}

.map{
width:100%;
height:400px;
border:0;
}

form{
background:white;
padding:20px;
border-radius:10px;
max-width:400px;
}

form input,form button{
width:100%;
padding:12px;
margin-top:10px;
}

form button{
background:#38bdf8;
border:none;
font-weight:bold;
}

footer{
background:#0f172a;
color:white;
text-align:center;
padding:20px;
}

</style>

</head>

<body>

<header>

<h1>Mạnh Hải</h1>

<nav>

<a href="#">Trang chủ</a>
<a href="#houses">Nhà đất</a>
<a href="#map">Bản đồ</a>
<a href="#contact">Liên hệ</a>

</nav>

</header>

<section class="hero">

<h2>Tìm nhà đất Hà Nội</h2>

<div class="search-box">

<input id="district" placeholder="Quận (Cầu Giấy, Hà Đông...)">

<input id="price" placeholder="Giá tối đa">

<button onclick="searchHouse()">Tìm kiếm</button>

</div>

</section>

<section id="houses">

<h2>Nhà đất mới nhất</h2>

<div class="grid" id="houseList"></div>

</section>

<section id="map">

<h2>Bản đồ Hà Nội</h2>

<iframe class="map"
src="https://maps.google.com/maps?q=ha%20noi&t=&z=12&ie=UTF8&iwloc=&output=embed">
</iframe>

</section>

<section id="contact">

<h2>Đăng ký xem nhà</h2>

<form>

<input placeholder="Tên">

<input placeholder="Số điện thoại">

<button>Gửi thông tin</button>

</form>

</section>

<footer>

© 2026 Mạnh Hải - Nhà đất Hà Nội

</footer>

<script>

const houses=[

{title:"Nhà Cầu Giấy",price:9,img:"https://images.unsplash.com/photo-1560518883-ce09059eeffa",district:"cầu giấy"},

{title:"Nhà Hà Đông",price:6,img:"https://images.unsplash.com/photo-1600585154340-be6161a56a0c",district:"hà đông"},

{title:"Đất Hoài Đức",price:3,img:"https://images.unsplash.com/photo-1501183638710-841dd1904471",district:"hoài đức"},

{title:"Biệt thự Tây Hồ",price:20,img:"https://images.unsplash.com/photo-1600585153490-76fb20a32601",district:"tây hồ"}

];

function render(data){

let html="";

data.forEach(h=>{

html+=`

<div class="card">

<img src="${h.img}">

<div class="card-body">

<h3>${h.title}</h3>

<p class="price">${h.price} tỷ</p>

</div>

</div>

`;

});

document.getElementById("houseList").innerHTML=html;

}

render(houses);

function searchHouse(){

const district=document.getElementById("district").value.toLowerCase();

const price=document.getElementById("price").value;

const filtered=houses.filter(h=>

(!district || h.district.includes(district)) &&

(!price || h.price<=price)

);

render(filtered);

}

</script>

</body>

</html>