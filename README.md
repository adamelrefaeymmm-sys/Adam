<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>adam</title>
</head>
<body>
<div class="content">
    

<label for="upload">upload</label>
<input id="upload" type="file" accept="image/*">
<br>

<canvas id="canvas"></canvas>
<br>
<div class="container">
<w>opacity</w>
<br>
<input type="range" id="opacity" min="0" max="100" value="100">
<br><br>
<w>contrast</w>
<br>
<input type="range" id="contrast" min="0" max="200" value="100">
<br><br>
<w>hue-rotate</w>
<br>
<input type="range" id="hue-rotate" min="0" max="360" value="0">
<br><br>
<w>saturate</w>
<br>
<input type="range" id="saturate" min="0" max="200" value="100">
<br><br>
<w>blur</w>
<br>
<input type="range" id="blur" min="0" max="10" value="0">
<br><br>
<w>brightness</w>
<br>
<input type="range" id="brightness" min="0" max="200" value="100">
<br><br>
<w>grayscale</w>
<br>
<input type="range" id="grayscale" min="0" max="100" value="0"><br>
<br><br>
<w>sepia</w>
<br>
<input type="range" id="sepia" min="0" max="100" value="0">
<br><br>
<w>invert</w>
<br>
<input type="range" id="invert" min="0" max="100" value="0">
<br>
</div>



<br><br>
<a id="download" download="image.png">Download</a>
<o id="reset" onclick="rese()">reset</o>


</div>




<script>
let img = new Image()
let download = document.getElementById("download");
let canvas = document.getElementById("canvas");
let ctx = canvas.getContext("2d");
let fil = document.getElementById("upload");
let reset = document.getElementById("reset");
let vup = document.getElementsByClassName("upload")

let opacity = document.getElementById("opacity");
let brightness=document.getElementById("brightness")
let contrast=document.getElementById("contrast")
let hue_rotate=document.getElementById("hue-rotate")
let saturate=document.getElementById("saturate")
let blur=document.getElementById("blur")
let grayscale = document.getElementById("grayscale");
let sepia=document.getElementById("sepia")
let invert=document.getElementById("invert")




function drawImage() {

    ctx.filter = `opacity(${opacity.value}%) brightness(${brightness.value}%) contrast(${contrast.value}%) hue-rotate(${hue_rotate.value}deg) saturate(${saturate.value}%) blur(${blur.value}px) grayscale(${grayscale.value}%) sepia(${sepia.value}%)
    invert(${invert.value}%)

    `;
    
    ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
}


opacity.oninput = drawImage;
brightness.oninput = drawImage;
contrast.oninput = drawImage;
hue_rotate.oninput = drawImage;
saturate.oninput = drawImage;
grayscale.oninput = drawImage;
blur.oninput = drawImage;
sepia.oninput = drawImage;
invert.oninput = drawImage;


fil.onchange = function () {
let file= new FileReader()
file.readAsDataURL(fil.files[0])
file.onload=function(){
img.src =file.result

}
    download.style.display="block"
    reset.style.display="block"
};



img.onload = function () {
    canvas.width = img.naturalWidth;
    canvas.height = img.naturalHeight;
    img.style.display = "none";
    drawImage();
};



//download//
download.onclick = () => {
  download.href = canvas.toDataURL("image/png");
  download.download = "edited.png";
};
function rese(){
opacity.value=100
saturate.value=100
brightness.value=100
contrast.value=100
blur.value=0
grayscale.value=0
hue_rotate.value=0
sepia.value=0
invert.value=0

drawImage()
}
window.onload= function(){
download.style.display="none"
reset.style.display="none"
}

fil.onchange = function(){
    download.style.display="block";
    reset.style.display="block";
    
    let reader = new FileReader();
    reader.readAsDataURL(fil.files[0]);
    reader.onload = function () {
        img.src = reader.result;
    };
};

</script>

<style>
    canvas{
position: absolute;
left: 50px;
border-radius: 5px;
width: 500px;
height: 500px;
    }
        #reset{
        width: 40px;
        height: 30px;
        background: green;
        position: absolute;
        right: 200px;
        bottom: 180px;
        border-radius: 10px;
        cursor: pointer;
        }
        label{
        position: absolute;
        right: 1000px;
        bottom: 180px;
        border-radius: 5px;
       border: 5px white dashed;
       cursor: pointer;
    }
    
    #download{
border-radius: 5px;
background: green;
position: absolute;
right: 350px;
bottom: 180px;
cursor: pointer;
color: white;
outline: none;
    }
    #upload{
        display: none;
    }
    #img{
max-width: 60vw;
max-height: 60vh;
    }
    body{
        background: #333;
        color: #fff;
    }
.container{
position: absolute;
top: 50px;
right: 20px;
}
input{
direction: rtl;
    width: 500px;
}
w{
    position: absolute;
    right: 2px;
}
.content{
width: 1500px;
height: 800px;
border-radius: 10px;
background: #222;
position: absolute;
left: 100px;
top: 20px;
}
@media (max-width: 1561px){
.container{
position: absolute;
left: 500px;
}
w{
position: absolute;
left: 450px;
}
#download{
position: absolute;
left: 500px;
bottom: 150px;
width: 80px;
}
#reset{
position: absolute;
left: 600px;
bottom: 150px;
}
.content{
width: 1100px;
}
label{
    position: absolute;
    left: 680px;
    bottom: 150px;
    border: 5px white dashed;
    width: 50px;
}
}
@media (max-width:990px){
.content{
position: absolute;
top: 300px;
left: 20px;
}


}
</style>



</body>
</html>
