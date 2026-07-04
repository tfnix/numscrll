
# numscrll
*Um scroll de números. W.I.P*
<br> <br>
[Demo](https://tfnix.github.io/numscrll/) <br>

_Abaixo vemos q a sequencia foi organizada em planos - cartesianos -  rotacionados em 36° ( 360° / 10 (num de 0..9)) n'um estilo muito bonito!_ <br> 

```js
  <div 
     className="wheel" 
     style={{ 
     transform: `translateZ(-1.54em) rotateX(${count * -36}deg)`,
     transition: isDragging 
     ? 'transform 0.06s linear' 
          : 'transform 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.15)' 
     }}
     >
       {[0, 1, 2, 3, 4, 5, 6, 7, 8, 9].map((num) => (
       <div 
          key={num} 
          className="face" 
          style={{ transform: `rotateX(${num * 36}deg) translateZ(1.54em)` }}
        >
        {num}
       </div>
     ))}
  </div>

```

PS: _Use as setas de direção up and down , eventos do mouse ou touch (em mobile)_ <br> <br>

_Made with AI assistence_ 😎

