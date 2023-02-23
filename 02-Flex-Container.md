Let's see some of the properties of the `parent` or `flex container`

## Wrap
By default the flexbox will not have any wrapping behaviour
* If we change to responsive mode and reduce the browser window width
* Then we will see the boxes are shrunk
* Set the property `flex-flow: row wrap;`
* And we will see when space is reduced, it will bring the children to next row
* default value is `flex-flow: row nowrap;`
* If we use `flex-flow: row wrap-reverse;` then the next line will be at the top instead of down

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

</pre>


## Row Reverse 
* Reverse means the axis will behave in opposite way
* Usually the main axis starts from left to right
* When we say row reverse then the axis will start from `right` to `left`
* We can have `flex-flow: row-reverse wrap` to display in a row from right side
* Or `flex-direction:row-reverse`

<pre>
//Row Reverse

Start(.)        <-------main-------------(.)End
                                          |
                                          |
                                          | cross
                                          |
                                          | 
                                          v 
                                         (.) 

</pre>

<pre>
//flex-flow: row-reverse wrap
               C   B   A
</pre>

## Column 
* Flex direction column means the the main and cross axis will be interchanged
* The main axis will become y axis & cross axis will become x axis
* We can have `flex-flow: column wrap` to display in a column
* Or ` flex-direction: column;`

<pre>
//Column

Start(.)--------cross ----->(.)End
      |
      |
      |
main  |
      | 
      v
     (.) Bottom                               

</pre>

<pre>
//flex-flow: column wrap

A
B
C
</pre>

## Column Reverse
* The column reverse makes the main axis as y axis but it starts from bottom to the top
* And the cross axis starts from left to right 
* We can have `flex-flow: column-reverse wrap` 
* Or the equivalent `flex-direction: column-reverse wrap`
<pre>
//Column

   Start(.)                      (.)End
      
         ^
         |
         |
 main    |
         |
         | 
Bottom  (.)  -------------------> 
                  cross                              

</pre>

<pre>
//flex-flow: column wrap

C
B
A
</pre>