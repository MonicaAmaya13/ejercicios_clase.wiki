
let i =0;
let x=0;
var R
var G
var B
//corre solo una vez cuando inicia el programa
function setup(){
    let red = random(0,255);
    R = red
    let green = random(0,255);
    G=green
    let blue = random(0,255);
    B=blue
    console.log("setup - frameCount:"+frameCount);
    
    //createCanvas: ancho, alto en píxeles
    createCanvas(400,400);
    
    background(red, green, blue);



    //background RGB : Define el color del fondo
    // RED --> background(255,0,0);
    // GREEN --> background(0,255, 0);
    // BLUE --> background(0,255, 0);


}

//corre continuamente después de la función setup
function draw(){
    console.log("draw - frameCount:"+frameCount);
    background(R,G,B);

    //boca
    fill(color("black"))
    ellipse(200,300,100,100)
    fill(R,G,B)
    stroke(R,G,B)
    ellipse(200,280,100,100)
    //ojos y nariz
    fill(color("black"))
    stroke(color("black"))
    ellipse(200,200, 100,80)
    ellipse(100,100, 50,50)
    ellipse(300,100, 50,50)
    fill(255,255,255)
    ellipse(110,100, 20,20)
    ellipse(310,100, 20,20)

    fill(0,255,0)
    rect (0,i,100,50)
    i=i+1;
    if (i==400){
        i=0
    }

    rect (x,0,100,50)
    i=i+1;
    if (i==400){
        i=0
    }
    
      //instrucciones a ejecutar en bucle

}