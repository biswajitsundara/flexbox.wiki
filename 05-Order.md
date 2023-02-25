We can set the order of flex items
* By default all the flex items have order as `zero ( 0 )`

## Example
```html
<style>
   .flex-item {
      border: 2px solid pink;
      width: 200px;
      height: 200px;
    }
    .flex-container {
       display: flex;
       max-width: 900px;
       height: 500px;
       margin: 10px;
       border: 5px solid rgb(90, 82, 82);
       flex-flow: row wrap;
    }
    .item1{
      order: 2
    }
    .item2{
      order: 1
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
<pre>
//This will display the items as below

C     B      A
0     1      2
</pre>