
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>SHOPQUANAO332 - Fashion Store</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f7f6f2;color:#171717;font-family:Arial,sans-serif}
header{background:white;padding:18px 5%;display:flex;justify-content:space-between;align-items:center;position:sticky;top:0;z-index:5;border-bottom:1px solid #ddd}
.logo{font-size:23px;font-weight:900;letter-spacing:1px}
.logo span{color:#c28b52}
button{cursor:pointer;border:0;padding:12px 17px}
.cart{background:#171717;color:white;border-radius:4px}
.hero{margin:20px auto;max-width:1200px;padding:45px 7%;min-height:350px;border-radius:8px;background:linear-gradient(90deg,#000b,#0001),url('https://images.unsplash.com/photo-1483985988355-763728e1935b?w=1200') center/cover;color:white;display:flex;align-items:center}
.hero h1{font-size:clamp(38px,7vw,65px);margin:10px 0}
.hero p{max-width:400px;line-height:1.7}
.gold{background:#c28b52;color:white}
.section{max-width:1200px;margin:40px auto;padding:0 5%}
.heading{display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:12px}
h2{font-size:27px}
.search{padding:12px;border:1px solid #ddd;border-radius:4px}
.filters{display:flex;gap:8px;margin:20px 0;flex-wrap:wrap}
.filters button{background:white;border:1px solid #ddd;border-radius:25px}
.filters .active{background:#171717;color:white}
.products{display:grid;grid-template-columns:repeat(4,1fr);gap:18px}
.product{background:white;border-radius:6px;overflow:hidden}
.product img{width:100%;height:260px;object-fit:cover}
.info{padding:13px}
.info h3{font-size:15px}
.price{color:#b47b42;font-weight:bold}
.old{color:#999;text-decoration:line-through;font-size:12px;margin-left:7px}
.add{width:100%;background:#171717;color:white;margin-top:12px}
.benefits{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
.benefit{background:white;padding:20px;text-align:center}
footer{background:#171717;color:white;text-align:center;padding:35px;margin-top:50px}
.overlay{display:none;position:fixed;inset:0;background:#0009;z-index:20;align-items:center;justify-content:center;padding:15px}
.panel{background:white;padding:22px;width:min(480px,100%);max-height:90vh;overflow:auto;border-radius:7px}
.panel input,.panel select,.panel textarea{width:100%;padding:12px;margin:8px 0 14px;border:1px solid #ddd}
.panel-head{display:flex;justify-content:space-between;align-items:center}
.close{background:#eee}
.primary{width:100%;background:#171717;color:white;margin-top:12px}
.cart-line{display:flex;justify-content:space-between;border-bottom:1px solid #ddd;padding:12px 0;gap:10px}
.total{display:flex;justify-content:space-between;margin-top:20px;font-weight:bold}
@media(max-width:850px){.products{grid-template-columns:repeat(2,1fr)}}
@media(max-width:500px){.products{gap:10px}.product img{height:200px}.benefits{grid-template-columns:1fr}.hero{margin:12px;min-height:300px}}
</style>
</head>
<body>
<header>
<div class="logo">SHOP<span>QUANAO332</span></div>
<button class="cart" onclick="openCart()">🛒 Giỏ hàng (<span id="count">0</span>)</button>
</header>

<section class="hero">
<div>
<small>NEW COLLECTION 2026</small>
<h1>MẶC ĐẸP.<br>SỐNG CHẤT.</h1>
<p>Khám phá bộ sưu tập thời trang nam nữ mới nhất. Phong cách riêng, chất riêng.</p>
<button class="gold" onclick="document.getElementById('products').scrollIntoView({behavior:'smooth'})">MUA NGAY</button>
</div>
</section>

<section class="section" id="products">
<div class="heading">
<div><h2>SẢN PHẨM NỔI BẬT</h2><small>Thời trang dành cho bạn</small></div>
<input class="search" id="search" placeholder="Tìm sản phẩm..." oninput="render()">
</div>
<div class="filters">
<button class="active" onclick="filter('all',this)">Tất cả</button>
<button onclick="filter('nam',this)">Nam</button>
<button onclick="filter('nu',this)">Nữ</button>
</div>
<div class="products" id="grid"></div>
</section>

<section class="section">
<h2>DỊCH VỤ CỦA CHÚNG TÔI</h2>
<div class="benefits">
<div class="benefit"><h3>🚚 Giao hàng</h3><p>Toàn quốc</p></div>
<div class="benefit"><h3>💎 Chất lượng</h3><p>Sản phẩm chọn lọc</p></div>
<div class="benefit"><h3>💬 Hỗ trợ</h3><p>Tư vấn tận tình</p></div>
</div>
</section>

<footer>
<div class="logo">SHOP<span>QUANAO332</span></div>
<p>Thời trang nam nữ - Phong cách của bạn</p>
<p>© 2026 SHOPQUANAO332</p>
</footer>

<div class="overlay" id="productModal">
<div class="panel">
<div class="panel-head"><h3 id="productName"></h3><button class="close" onclick="hide('productModal')">✕</button></div>
<p class="price" id="productPrice"></p>
<label>Kích cỡ</label>
<select id="size"><option>S</option><option>M</option><option>L</option><option>XL</option><option>XXL</option></select>
<label>Màu sắc</label>
<select id="color"><option>Đen</option><option>Trắng</option><option>Be</option><option>Nâu</option><option>Xanh</option></select>
<label>Số lượng</label>
<input type="number" id="qty" min="1" value="1">
<button class="primary" onclick="addCart()">THÊM VÀO GIỎ</button>
</div>
</div>

<div class="overlay" id="cartModal">
<div class="panel">
<div class="panel-head"><h3>GIỎ HÀNG</h3><button class="close" onclick="hide('cartModal')">✕</button></div>
<div id="cartItems"></div>
<div class="total"><span>Tổng tiền</span><span id="total">0đ</span></div>
<button class="primary" onclick="checkout()">ĐẶT HÀNG</button>
</div>
</div>

<div class="overlay" id="checkoutModal">
<div class="panel">
<div class="panel-head"><h3>THÔNG TIN ĐẶT HÀNG</h3><button class="close" onclick="hide('checkoutModal')">✕</button></div>
<form onsubmit="placeOrder(event)">
<input id="customer" placeholder="Họ và tên" required>
<input id="phone" placeholder="Số điện thoại" type="tel" required>
<textarea id="address" placeholder="Địa chỉ nhận hàng" required></textarea>
<button class="primary" type="submit">XÁC NHẬN ĐẶT HÀNG</button>
</form>
</div>
</div>

<script>
const products=[
{id:1,name:"Áo thun basic nam",cat:"nam",price:189000,old:250000,img:"https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=600"},
{id:2,name:"Áo khoác nam",cat:"nam",price:459000,old:550000,img:"https://images.unsplash.com/photo-1551028719-00167b16eac5?w=600"},
{id:3,name:"Áo sơ mi nam",cat:"nam",price:299000,old:350000,img:"https://images.unsplash.com/photo-1603252109303-2751441dd157?w=600"},
{id:4,name:"Quần jean nam",cat:"nam",price:399000,old:490000,img:"https://images.unsplash.com/photo-1542272604-787c3835535d?w=600"},
{id:5,name:"Váy nữ thanh lịch",cat:"nu",price:359000,old:430000,img:"https://images.unsplash.com/photo-1595777457583-95e059d581b8?w=600"},
{id:6,name:"Áo kiểu nữ",cat:"nu",price:229000,old:290000,img:"https://images.unsplash.com/photo-1551163943-3f6a855d1153?w=600"},
{id:7,name:"Áo khoác nữ",cat:"nu",price:489000,old:590000,img:"https://images.unsplash.com/photo-1548624149-f2e7c6c5c7d5?w=600"},
{id:8,name:"Quần nữ thời trang",cat:"nu",price:329000,old:390000,img:"https://images.unsplash.com/photo-1509551388413-e18d0ac5d495?w=600"}
];
let category="all",selected=null,cart=[];
function money(n){return n.toLocaleString("vi-VN")+"đ"}
function render(){
let q=document.getElementById("search").value.toLowerCase();
let arr=products.filter(p=>(category==="all"||p.cat===category)&&p.name.toLowerCase().includes(q));
document.getElementById("grid").innerHTML=arr.map(p=>`
<div class="product">
<img src="${p.img}" alt="${p.name}">
<div class="info">
<small>${p.cat==="nam"?"NAM":"NỮ"}</small>
<h3>${p.name}</h3>
<span class="price">${money(p.price)}</span>
<span class="old">${money(p.old)}</span>
<button class="add" onclick="choose(${p.id})">CHỌN MUA</button>
</div></div>`).join("")||"<p>Không tìm thấy sản phẩm.</p>";
}
function filter(c,b){category=c;document.querySelectorAll(".filters button").forEach(x=>x.classList.remove("active"));b.classList.add("active");render()}
function choose(id){
selected=products.find(p=>p.id===id);
document.getElementById("productName").textContent=selected.name;
document.getElementById("productPrice").textContent=money(selected.price);
show("productModal");
}
function show(id){document.getElementById(id).style.display="flex"}
function hide(id){document.getElementById(id).style.display="none"}
function addCart(){
let size=document.getElementById("size").value,color=document.getElementById("color").value;
let qty=Math.max(1,Number(document.getElementById("qty").value)||1);
let old=cart.find(x=>x.id===selected.id&&x.size===size&&x.color===color);
if(old)old.qty+=qty;else cart.push({...selected,size,color,qty});
update();hide("productModal");alert("Đã thêm vào giỏ hàng!");
}
function update(){
document.getElementById("count").textContent=cart.reduce((s,x)=>s+x.qty,0);
document.getElementById("cartItems").innerHTML=cart.length?cart.map((x,i)=>`
<div class="cart-line"><div><b>${x.name}</b><br><small>Size ${x.size} - ${x.color} - SL ${x.qty}</small><br>${money(x.price*x.qty)}</div><button onclick="removeItem(${i})">Xóa</button></div>`).join(""):"Giỏ hàng đang trống.";
document.getElementById("total").textContent=money(cart.reduce((s,x)=>s+x.price*x.qty,0));
}
function removeItem(i){cart.splice(i,1);update()}
function openCart(){update();show("cartModal")}
function checkout(){if(!cart.length){alert("Giỏ hàng trống!");return}hide("cartModal");show("checkoutModal")}
function placeOrder(e){
e.preventDefault();
let order={name:document.getElementById("customer").value,phone:document.getElementById("phone").value,address:document.getElementById("address").value,items:cart,total:cart.reduce((s,x)=>s+x.price*x.qty,0),date:new Date().toLocaleString("vi-VN")};
let orders=JSON.parse(localStorage.getItem("shopquanao332_orders")||"[]");
orders.push(order);localStorage.setItem("shopquanao332_orders",JSON.stringify(orders));
cart=[];update();hide("checkoutModal");
alert("Đơn hàng đã lưu trên thiết bị này. Chưa gửi về cửa hàng.");
e.target.reset();
}
render();update();
</script>
</body>
</html>
