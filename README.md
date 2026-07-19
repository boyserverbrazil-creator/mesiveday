<DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Mensive ❤️</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, Helvetica, sans-serif;
}

body{
    background:linear-gradient(135deg,#ff9ec4,#ffd6e8);
    display:flex;
    justify-content:center;
    align-items:center;
    min-height:100vh;
    overflow:hidden;
}

.card{
    width:90%;
    max-width:450px;
    background:white;
    border-radius:20px;
    padding:30px;
    text-align:center;
    box-shadow:0 10px 25px rgba(0,0,0,.2);
    animation:fade .8s;
}

h1{
    color:#ff3b7d;
    margin-bottom:15px;
}

h2{
    color:#555;
    margin-bottom:20px;
}

p{
    line-height:1.8;
    color:#444;
    margin-bottom:20px;
}

button{
    padding:12px 25px;
    border:none;
    background:#ff3b7d;
    color:white;
    font-size:16px;
    border-radius:30px;
    cursor:pointer;
    transition:.3s;
}

button:hover{
    transform:scale(1.08);
}

#surat{
    display:none;
    margin-top:20px;
    animation:fade 1s;
}

@keyframes fade{
    from{
        opacity:0;
        transform:translateY(20px);
    }
    to{
        opacity:1;
        transform:translateY(0);
    }
}

.heart{
    position:fixed;
    color:red;
    animation:fall linear forwards;
}

@keyframes fall{
    from{
        transform:translateY(-10vh);
    }
    to{
        transform:translateY(110vh);
    }
}
</style>

</head>
<body>

<div class="card">

<h1>❤️ Happy Mensive ❤️</h1>

<h2>Praditia & Nasma</h2>

<p>
20 Juni 2026 menjadi awal cerita kita.
Hari ini genap satu bulan perjalanan kita bersama.
</p>

<button onclick="bukaSurat()">
💌 Buka Surat
</button>

<div id="surat">

<p>
Hai Nasma 🤍
<br><br>

Selamat mensive 1 bulan yaa.

Terima kasih sudah hadir di hidupku dan membuat hari-hariku terasa lebih berwarna.

Mungkin perjalanan kita masih sangat panjang, dan pasti akan ada banyak tantangan di depan.

Tapi aku berharap kita selalu saling menguatkan, saling percaya, dan tetap memilih satu sama lain.

Semoga mensive pertama ini menjadi awal dari banyak momen indah yang akan kita lewati bersama.

Terima kasih sudah menjadi bagian dari hidupku.

🤍

<b>I Love You ❤️</b>

<br><br>

- Praditia -
</p>

</div>

</div>

<script>

function bukaSurat(){

document.getElementById("surat").style.display="block";

for(let i=0;i<40;i++){

let heart=document.createElement("div");

heart.className="heart";

heart.innerHTML="❤️";

heart.style.left=Math.random()*100+"vw";

heart.style.fontSize=(15+Math.random()*25)+"px";

heart.style.animationDuration=(3+Math.random()*4)+"s";

document.body.appendChild(heart);

setTimeout(()=>{
heart.remove();
},7000);

}

}

</script>

</body>
</html>
