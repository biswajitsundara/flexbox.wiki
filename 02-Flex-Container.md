Let's see some of the properties of the `parent` or `flex container`

## Flex Flow
By default the flexbox will not have any wrapping behaviour
* If we change to responsive mode and reduce the browser window width
* Then we will see the boxes are shrunk
* Set the property `flex-flow: row wrap;`
* And we will see when space is reduced, it will bring the children to next row
* default value is `flex-flow: row nowrap;`
* If we use `flex-flow: row wrap-reverse;` then the next line will be at the top instead of down
* We can have `flex-flow: column wrap` to display in a column
* We can have `flex-flow: row-reverse wrap` to display in a row from right side
* We can have `flex-flow: column-reverse wrap` to display in a column from bottom to top

```html
  .flex-container{
      display:flex;
      margin: 10px;
      padding: 30px;
      border:5px solid rgb(90, 82, 82);
      flex-flow: row nowrap;
   }
```
<pre>
//default
A B C D

//flex-flow: row wrap
A      B     C
D

//flex-flow: row wrap-reverse
D
A      B     C


//flex-flow: column wrap
A
B
C

//flex-flow: row-reverse wrap
      C   B   A
</pre>
