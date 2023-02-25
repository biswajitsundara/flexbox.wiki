Align Self is the property for the flex items and not for the flex container.
* This will align the item in the cross axis
* This is similar to the `align-items` however that was for all items inside container and this is for a single item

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
      align-self: flex-end;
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
This will move the `item 1` to the end of the cross axis
<pre>
    .----------------->
    |      B    C
    |
    |
    |
    | A
    v
</pre>


## Note
* Some other valid values are `flex-start` or `start`
* `flex-end`/`end`, `center`, `stretch`
* The stretch property will make the element in equal sizes to other elements.