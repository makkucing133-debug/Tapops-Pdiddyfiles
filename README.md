<!DOCTYPE html>
<html>
<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>TAPOPS DATABASE</title>

<style>

body{
    background:black;
    color:#00ff00;
    font-family:monospace;
    text-align:center;
}

#logo,#virus,#menu,#file{
    height:100vh;
    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;
}

#virus,#menu,#file{
    display:none;
}

img{
    width:250px;
    border:2px solid white;
}

.warning{
    color:red;
}

button{
    background:black;
    color:#00ff00;
    border:2px solid #00ff00;
    padding:15px;
    margin:10px;
    font-size:18px;
}

.bar{
    width:300px;
    height:20px;
    border:2px solid #00ff00;
}

#progress{
    width:0%;
    height:100%;
    background:#00ff00;
}

</style>

</head>

<body>


<audio id="alarm" src="audio/alarm.mp3"></audio>



<!-- LOGO TAPOPS -->

<div id="logo">

<img src="images/logo.png">

<h1>TAPOPS DATABASE</h1>

<p>Loading classified archive...</p>

</div>




<!-- WARNING -->

<div id="virus">

<h1 class="warning">
⚠ WARNING ⚠
</h1>

<p>Unknown file detected</p>

<p>Scanning system...</p>


<div class="bar">
<div id="progress"></div>
</div>


</div>




<!-- MENU -->

<div id="menu">

<h1>TAPOPS CLASSIFIED ARCHIVE</h1>


<button onclick="openFile('001')">
FILE 001
</button>


<button onclick="openFile('003')">
FILE 003
</button>


<button onclick="openFile('004')">
FILE 004
</button>


<button onclick="openFile('005')">
FILE 005
</button>


</div>





<!-- FAIL -->

<div id="file">

<h1 id="title"></h1>

<img id="photo">

<p id="text"></p>


<button onclick="back()">
⬅ BACK
</button>


</div>






<script>


let alarm=document.getElementById("alarm");


// Logo keluar selepas 2 saat

setTimeout(()=>{


document.getElementById("logo").style.display="none";


document.getElementById("virus").style.display="flex";



alarm.loop=true;

alarm.play().catch(()=>{});



let progress=document.getElementById("progress");

let load=0;



let scan=setInterval(()=>{


load+=2;

progress.style.width=load+"%";



if(load>=100){


clearInterval(scan);


alarm.pause();

alarm.currentTime=0;


document.getElementById("virus").style.display="none";


document.getElementById("menu").style.display="flex";


}



},60);



},2000);






function openFile(id){


document.getElementById("menu").style.display="none";

document.getElementById("file").style.display="flex";



let title=document.getElementById("title");

let photo=document.getElementById("photo");

let text=document.getElementById("text");




if(id=="001"){

title.innerHTML="TAPOPS FILE 001";

photo.src="images/file001.jpg";

text.innerHTML="TAPOPS classified information.";

}



if(id=="003"){

title.innerHTML="TAPOPS FILE 003";

photo.src="images/file003.jpg";

text.innerHTML="Restricted archive.";

}



if(id=="004"){

title.innerHTML="TAPOPS FILE 004";

photo.src="images/file004.jpg";

text.innerHTML="Secret investigation data.";

}



if(id=="005"){

title.innerHTML="TAPOPS FILE 005";

photo.src="images/file005.jpg";

text.innerHTML="Final classified document.";

}



}





function back(){


document.getElementById("file").style.display="none";


document.getElementById("menu").style.display="flex";


}


</script>


</body>
</html>
