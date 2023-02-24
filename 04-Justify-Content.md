Justify content positions the elements on `main axis` (default left to right X axis)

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
        width: 900px;
        height: 500px;
        margin: 10px;
        border: 5px solid rgb(90, 82, 82);
        flex-flow: row wrap;
        justify-content: flex-start;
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

## Start
* This will position the elements on `left` side of the main axis
* We can set the property as `flex-start` or `start`
<pre>
             main axis
       .------------------>
       | A B C
       |
cross  |
       |
       |
       v
</pre>

## Center
* This will position the elements on `middle` of the main axis
* We can set the property as `center`
<pre>
             main axis
       .------------------>
       |       A B C
       |
cross  |
       |
       |
       v
</pre>

## End
* This will position the elements on `right` side of the main axis
* We can set the property as `flex-end` or `end`
<pre>
             main axis
       .------------------>
       |              A B C
       |
cross  |
       |
       |
       v
</pre>

## How to position an element at the center of the screen
* So that means the element should be at the middle of the main axis and cross axis
* Set the below properties
```html
  align-items: center;
  justify-content: center;
```

<pre>
             main axis
       .------------------>
       |              
       |
cross  |       A B C
       |
       |
       v
</pre>

## Note
* We can combine with flex-direction, wrap, reverse etc
* Remember it will position the elements which ever is the main axis.
* When `flex-direction: row` or default, then the justify-content will be from left to right
* However `flex-direction: column` the axis will be interchanged and the justify-content will be from top to bottom