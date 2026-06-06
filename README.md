# How-deep-I-turn-a-stencil-here
ย้อนกลับข้อความภาษาไทย
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ML Topup</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;}
body{
font-family:Arial,sans-serif;
background:linear-gradient(135deg,#0f172a,#1e3a8a);
color:white;
min-height:100vh;
display:flex;
justify-content:center;
align-items:center;
padding:20px;
}
.card{
background:#fff;
color:#333;
width:100%;
max-width:500px;
padding:25px;
border-radius:15px;
box-shadow:0 10px 25px rgba(0,0,0,.3);
}
h1{
text-align:center;
margin-bottom:20px;
color:#2563eb;
}
input,select{
width:100%;
padding:12px;
margin:8px 0;
border:1px solid #ddd;
border-radius:8px;
}
button{
width:100%;
padding:12px;
border:none;
background:#2563eb;
color:white;
border-radius:8px;
cursor:pointer;
font-size:16px;
}
button:hover{
background:#1d4ed8;
}
.result{
margin-top:15px;
padding:10px;
background:#f3f4f6;
border-radius:8px;
}
</style>
</head>
<body>

<div class="card">
<h1>เติมเพชร Mobile Legends</h1>

<input type="text" id="uid" placeholder="กรอก UID">

<input type="text" id="zone" placeholder="กรอก Zone ID">

<select id="package">
<option>86 Diamonds - 25 บาท</option>
<option>172 Diamonds - 50 บาท</option>
<option>257 Diamonds - 75 บาท</option>
<option>344 Diamonds - 100 บาท</option>
<option>706 Diamonds - 200 บาท</option>
</select>

<button onclick="submitOrder()">สั่งซื้อ</button>

<div class="result" id="result">
รอการสั่งซื้อ...
</div>

</div>

<script>
function submitOrder(){
const uid=document.getElementById('uid').value;
const zone=document.getElementById('zone').value;
const pack=document.getElementById('package').value;

if(!uid || !zone){
alert('กรุณากรอก UID และ Zone ID');
return;
}

document.getElementById('result').innerHTML=
`
<b>รายการสั่งซื้อสำเร็จ</b><br>
UID: ${uid}<br>
Zone: ${zone}<br>
แพ็กเกจ: ${pack}
`;
}
</script>

</body>
</html>
