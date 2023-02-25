The flex-shrink property specifies how much the item will shrink compared to others item inside that container

## Example

```html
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
        width: 200px;
        flex-shrink: 1;
      }

      .item2 {
        border: 2px solid pink;
        width: 200px;
        flex-shrink: 2;
      }

      .item3 {
        border: 2px solid pink;
        width: 200px;
        flex-shrink: 1;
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
As we can see when the screen width is reduced B shrinks twice as of other elements A, B 
<pre>
   .---------------------.
   |   A   |  B  | C     |
   |       |     |       |       
   |       |     |       |       
   |       |     |       |       
   |       |     |       |       
   .---------------------.        
</pre>