The flex-basis CSS property sets the initial main size of a flex item.

## Example

``` html
 <style>
      .flex-container {
        display: flex;
        max-width: 900px;
        height: 500px;
        margin: 10px;
        border: 5px solid rgb(90, 82, 82);
        flex-flow: row nowrap;
      }

      .item1 {
        border: 2px solid pink;
        flex-basis: 0;
      }

      .item2 {
        border: 2px solid pink;
        flex-basis: 150px;
      }

      .item3 {
        border: 2px solid pink;
        flex-basis: auto;
      }
 </style>
```

```html
    <div class="flex-container">
      <div class="flex-item item1">A</div>
      <div class="flex-item item2">B</div>
      <div class="flex-item item3">C</div>
    </div>
```

## Output
The flexbasis `auto` or `0` will not have any initial width in this case 
* And `150px` initial width will be added to item2
* When the screen size is reduced, element B will also reduce it's width

<pre>
   .-----------------------------.
   |A|  B   |C|
   | |      | |
   | |      | |
   | |      | |
   | |      | |
   .-----------------------------.        
</pre>
