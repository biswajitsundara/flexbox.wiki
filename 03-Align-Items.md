Align items position our elements in the cross axis (default is top to bottom, Y axis)

## Start
This is the default value and it starts from the top
* We can set `flex-start` or `start` as the value

```html
 <style>
      .flex-item {
        border: 2px solid pink;
        width: 200px;
        height: 200px;
      }
      .flex-container {
        display: flex;
        width: 900px;
        height: 500px;
        margin: 10px;
        border: 5px solid rgb(90, 82, 82);
        flex-flow: row wrap;
        align-items: start;
      }
    </style>
```
```html
   <div class="flex-container">
      <div class="flex-item">A</div>
      <div class="flex-item">B</div>
      <div class="flex-item">C</div>
   </div>
```
<pre>
          main axis
       .---------------------
       | A   B   C
       |
 cross |
       |
       |  
</pre>

## Center
* This will move the elements to the middle of the cross axis
* The value is `align-items: center;`
<pre>
          main axis
       .---------------------
       | 
       |
 cross |  A   B   C
       |
       |  
</pre>

## End
* This will move the elements to the end of the cross axis
* The value is `align-items: end;`
* We can set the value as `flex-end` or `end`
<pre>
          main axis
       .---------------------
       | 
       |
 cross |  
       |
       | A   B   C 
</pre>

## Note
* We can combine with flex direction, wrap, reverse etc
* Remember whatever we set, it will position the elements on whichever is the cross axis.
* When `flex-direction: row` or default, then the align-items will be from top to bottom
* However `flex-direction: column` the axis will be interchanged and the align-items will be from left to right