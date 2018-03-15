Welcome to the N-is-for-Knowledge wiki!

Things to not forget (that you always screw up)
-IOT run a for loop through a length of spans, the best way to do it is 
var whatever = document.getElementByTageName('span')
for (let i = 0; i < whatever.length; i++) {
    whatever[i].addEventListener('click', clickResponse)