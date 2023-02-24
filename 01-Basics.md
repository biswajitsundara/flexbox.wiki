Flexbox or flexible box is a css layout module that helps in arranging the elements on screen
* This is helpful in building responsive websites.

## Overview
Basically we will have a `container` (parent) and then `flex items` (children)
* And we have the property at the parent level `display:flex`
* By default html will have elements one after another like a stack in one column
* Once we set the `display:flex` then the elements will move to one row
<pre>
//Default HTML behaviour
div A
div B
div C

//After adding display:flex
divA     divB     divC
</pre>

## Example
Add the below style at the header section.
```html
<style>
        .flex-item{
           border:2px solid pink;
           width: 200px;
           height: 200px;
        }
        .flex-container{
            display:flex;
            margin: 10px;
            padding: 30px;
            border:5px solid rgb(90, 82, 82);
        }
</style>
```
Then use the HTML code below
```html
<body>
    <div class="flex-container" >
        <div class="flex-item"> A </div>
        <div class="flex-item"> B </div>
        <div class="flex-item"> C </div>
    </div>
</body>
```
## Axis
The flex box has 2 axis 
* **Main Axis** : x axis, left to right
* **Cross axis** (y axis, top to bottom)
* The starting point is called `start` and ending point is called `end` for both the axis
* E.g main start, main end, cross start, cross end.
* The width of the axis is called `size` e.g main axis size

Note: 
* Never set width of the parent container, instead set `max-width`
* Prefer to Set the margin & padding.
* The children element can have height & width.