<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Surat Izin...</title>

<style>
body{
    margin:0;
    padding:0;
    background:black;
    color:#b30000;
    font-family:'Courier New', monospace;
    overflow:hidden;
    text-align:center;
}

.box{
    max-width:600px;
    margin:120px auto;
    padding:30px;
    border:2px solid #800000;
    box-shadow:0 0 40px red;
    background:rgba(0,0,0,0.95);
}

h1{
    color:red;
    text-shadow:0 0 15px red;
}

/* Start screen */
#startScreen{
    position:fixed;
    top:0;
    left:0;
    width:100%;
    height:100%;
    background:black;
    color:white;
    display:flex;
    align-items:center;
    justify-content:center;
    font-size:22px;
    z-index:10000;
    cursor:pointer;
}

/* Flash */
#flash{
    position:fixed;
    width:100%;
    height:100%;
    background:white;
    opacity:0;
    z-index:9998;
}

/* Jumpscare */
#jumpscare{
    position:fixed;
    top:0;
    left:0;
    width:100%;
    height:100%;
    background:black;
    display:none;
    align-items:center;
    justify-content:center;
    z-index:9999;
}

#jumpscare img{
    width:100%;
    height:100%;
    object-fit:cover;
    animation:shake 0.15s infinite;
}

@keyframes shake{
    0%{transform:translate(5px,5px);}
    25%{transform:translate(-5px,5px);}
    50%{transform:translate(5px,-5px);}
    75%{transform:translate(-5px,-5px);}
    100%{transform:translate(5px,5px);}
}
</style>
</head>
<body>

<div id="startScreen">Klik Untuk Membuka Surat...</div>

<div id="flash"></div>

<div id="jumpscare">
    <img src="356392952c6fb3403dd7629c4c939da7.jpg">
</div>

<div class="box">
    <h1>SURAT IZIN SEKOLAH</h1>
    <p>
    Dengan ini saya menyatakan bahwa:<br><br>
    Atas Nama: <b>Muhit Abdu al Fatah</b><br><br>
    Tidak dapat mengikuti kegiatan belajar hari ini
    karena kondisi yang tidak memungkinkan.<br><br>
    Mohon dimaklumi.
    </p>
</div>

<audio id="scream">
<source src="https://www.soundjay.com/human/sounds/scream-01.mp3" type="audio/mpeg">
</audio>

<script>

document.getElementById("startScreen").addEventListener("click", function(){

    this.style.display="none";

    let jump = document.getElementById("jumpscare");
    let flash = document.getElementById("flash");
    let sound = document.getElementById("scream");

    // Flash putih
    flash.style.opacity="1";
    setTimeout(()=>{ flash.style.opacity="0"; },120);

    // Getar HP
    if(navigator.vibrate){
        navigator.vibrate([300,150,300]);
    }

    // Tampilkan jumpscare
    jump.style.display="flex";
    sound.play();

    setTimeout(function(){
        jump.style.display="none";
    },1800);

});
</script>

</body>
</html>
