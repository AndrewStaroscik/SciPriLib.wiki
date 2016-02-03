##[d3 elements](#d3Elem) 
<b>[swtch](#swtch)</b> - a set of methods to render and modify a switch as svg controlled by d3. 

##[Formatting](#formatting)
<b>[niceExp](#niceExp)</b> -  sp.niceExp(n, len) - takes a number and returns an object containing a string to render an exponential number in html along with other information about the number rounded to len (the second argument).

##[Numerical Operations](#numop)
<b>[rndToX](#rndToX)</b> -  sp.rndToX(n, x) - takes a number and rounds it to x decimal places

***

***

***
### <a name="d3Elem">Adding SVG elements with d3</a>
<a name="swtch">`sP.swtch`</a> - Points to an object that contains methods for creating, rendering and updating an svg switch this [gist](http://bl.ocks.org/AndrewStaroscik/6cd072b09a909f8ac7c5) shows the switch calls on an item that does not use [pym](http://blog.apps.npr.org/pym.js/dist/pym.js) for scaling

* `sP.swtch.newSwtch(o,p)` - need to document

* `sP.swtch.renderSwtch(svg, o)` - need to document

* `sP.swtch.toggleSwitch(svg, o, p)` - - need to document


### <a name="formatting">Formatting</a>

<a name="niceExp">`sP.niceExp(n,[len])`</a> - Function to deal with the desire to format exponents as nx10^n in html rather than with e notation.  Takes the number and an optional number of decimal places to put on the number. It returns an object with information about the conversion process to make the back calculating easier if the number needs to displayed as html and also used again as a number

```js
sP.niceExp(0.00005678,3);
/** 
 * returns: 
 *   {
 *     exp: -5
 *     nForExp: 5.678
 *     nForExpShort: 5.678
 *     nNice: "5.678&#215;10<sup>-5</sup>"
 *     raw: 0.00005678
 *     rawShort: 0
 *  }
 *
 * use sP.niceExp(0.00005678,3).nNice to get the html string. 
 **/
```

### <a name="numop">Numerical Operations</a>

<a name="rndToX">`sP.rndToX(n,x)`</a> - takes two values (n and x) and returns n rounded to the sepcified number of decimal points (x). Similar to the internal function toFixed but returns a number not a string.

```js
sP.rndToX(234.56789,3); // returns 234.57
```

***