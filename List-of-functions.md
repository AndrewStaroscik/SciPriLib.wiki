##[d3 elements](#d3Elem) 
<b>[swtch](#swtch)</b> - a set of methods to render and modify a switch as svg controlled by d3. 

##[Formatting](#formatting)
<b>[niceExp](#niceExp)</b> -  sp.niceExp(n, len) - takes a number and returns an object containing a string to render an exponential number in html along with other information about the number rounded to len (the second argument).

##[Numerical Operations](#numop)
<b>[rndToX](#rndToX)</b> -  sP.rndToX(n, x) - takes a number and rounds it to x decimal places

##[Element Scaling](#elscale) - Methods used with the [pymjs](http://blog.apps.npr.org/pym.js/) iFrame embed system.
<b>[pf](#pfobj)</b> - A set of methods for resizing elements.

<b>[pf.scEl](#pfscel)</b> - sP.pf.scEl(v,n,o, aR) - Generic function for resizing an attribute based on the relative change of another attribute.

<b>[pf.setFrame](#pfsetframe)</b> - sP.pf.setFrame(id, dim, cW, max, min) - Specifically for resetting the height and widths of a div based on size and aspect ratio of a container.

***

***

***
### <a name="d3Elem">Adding SVG elements with d3</a>
#####<a name="swtch">`sP.swtch`</a>
Points to an object that contains methods for creating, rendering and updating an svg switch this [gist](http://bl.ocks.org/AndrewStaroscik/6cd072b09a909f8ac7c5) shows the switch calls on an item that does not use [pym](http://blog.apps.npr.org/pym.js/dist/pym.js) for scaling

* `sP.swtch.newSwtch(o,p)` - need to document

* `sP.swtch.renderSwtch(svg, o)` - need to document

* `sP.swtch.toggleSwitch(svg, o, p)` - - need to document


### <a name="formatting">Formatting</a>

#####<a name="niceExp">`sP.niceExp(n,[len])`</a>
Function to deal with the desire to format exponents as nx10^n in html rather than with e notation.  Takes the number and an optional number of decimal places to put on the number. It returns an object with information about the conversion process to make the back calculating easier if the number needs to displayed as html and also used again as a number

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

#####<a name="rndToX">`sP.rndToX(n,x)`</a> 
takes two values (n and x) and returns n rounded to the sepcified number of decimal points (x). Similar to the internal function toFixed but returns a number not a string.

```js
sP.rndToX(234.56789,3); // returns 234.57
```


### <a name="elscale">Element Scaling</a>
<a name="pfobj">`sP..pf...`</a> - object containing other methods 

#####<a name="pfscel">`sp.pF.scEl(v,n,o, aR)`</a>
Generic function for resizing an attribute based on the relative change of another attribute. Designed to work with pymjs so the other attribute is the original width of the surrounding div and the current width of that same div

Takes 4 parameters: 
* v: the value to adjust. This should be the value at full or original size. 
* n: new width of the reference attribute. With pymjs it is usually the width of the resized containing div. 
* o: original width of the reference attribute. With pymjs this is usually the original width of the resizable containing div.
* aR: aspect ratio if height change is needed. will default to 1 if nothing entered.

```js
sP.pF.scEl(10, 100, 200, 1); // returns 5
```

10 is the size of the attribute when the illustration loads at full size. calculation is: (10 * 100 / 200) * 1

#####<a name="pfsetframe">`sp.pF.setFrame(id, dim, cW, max, min)`</a>
Specifically for resetting the height and widths of a div based on size and aspect ratio of a container. Designed to work with pymjs. Takes information about the div and the scaling of the container and resets it. There is no return. The function does the resizing. 

Takes 4 parameters: 
* id: the id of the div. ***Required*** method only works on one div at a time identified by its unique id. 
* dim:the width and height of element at full size in the form of [w,h] ***Needs to be an array***
* cW: the current width of the container pymjs is using to rescale everything. Will be used to scale to element appropriately.  
* max: maximum width of the containing div - div won't get any bigger than this should match dim[0]
* min: minimum width of the containing div - div won't get any smaller than this. 
```js
sP.pF.setFrame("testdiv", [200,100], 75, 200, 10);
```

Will find the div with id testdiv and scale it to 75px by 37.5px. Will not let the div get any bigger than 200x100 or any smaller than 10x5. See a messy example of the sP.pf functions at [this bl.ock](http://bl.ocks.org/AndrewStaroscik/fd920812330db427f0b1)

***