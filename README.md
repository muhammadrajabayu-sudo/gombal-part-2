<!DOCTYPE html>
<html>
<head>
<title>Pesan Untuk Kamu</title>

<style>
body{
    background: linear-gradient(135deg,#ff9a9e,#fad0c4);
    font-family: Arial;
    text-align: center;
    margin-top: 100px;
}

h1{
    color:white;
}

button{
    padding:15px 30px;
    font-size:18px;
    border:none;
    border-radius:10px;
    cursor:pointer;
}

#pesan{
    margin-top:30px;
    font-size:22px;
    color:white;
}
</style>

</head>

<body>

<h1>Klik terus ya 😊</h1>

<button onclick="gombal()">Klik Aku</button>

<p id="pesan"></p>

<script>

let kata = [
"Kamu tau ga? Dari sekian banyak bintang di langit, yang paling terang tetap kamu ✨",
"terus kamu tau gk kalau kamu itu adalah alasan kenapa aku senyum selalu😊",
"Kalau kamu jadi matahari, aku rela jadi bumi… biar selalu mengelilingimu ☀️",
"Sejak kenal kamu, Google kalah… karena semua yang aku cari ada di kamu ❤️"
];

let akhir = "Dan sebenarnya... semua kata tadi cuma pembuka. Yang ingin aku bilang adalah: kamu itu cantik banget dah!! 💖";

let hitung = 0;

function gombal(){

if(hitung < kata.length){
document.getElementById("pesan").innerHTML = kata[hitung];
hitung++;
}
else{
document.getElementById("pesan").innerHTML = akhir;
}

}

</script>

</body>
</html>
