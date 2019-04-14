Welcome to the JS-UI5-Scholars-Training wiki!

## Here's why we use: 
  1. **HTML** to define the content of web pages

   2. **CSS** to specify the layout of web pages

   3. **JavaScript** to program the behavior of web pages

### HTML
 stands for **Hyper Text Markup Language**, which is the most widely used language on Web to write Web Pages.
**[Explore here ](https://www.w3schools.com/html/default.asp)**

```
<!DOCTYPE html>
<html>
   <head>
      <title>This is document title</title>
   </head>	
   <body>
      <h1>This is a heading</h1>
      <p>Document content goes here.....</p>
   </body>	
</html>

````
### CSS
stands for **Cascading Style Sheets**.
CSS can be added to HTML elements in **3 ways**:

> **Inline** - by using the style attribute in HTML elements.
```
<h1 style="color:blue;">This is a Blue Heading</h1>
````

> **Internal** - by using a `<style>` element in the` <head>` section.
```

<!DOCTYPE html>
<html>
<head>
<style>
     body {background-color: powderblue;}
     h1   {color: blue;}
     p    {color: red;}
</style>

<!-- or Importing withing <style> -->
<style type="text/css">
     @import url("css/styles.css");
</style>

</head>
<body>

<h1>This is a heading</h1>
<p>This is a paragraph.</p>

</body>
</html>
````

> **External** - by using an external CSS file. To use an external style sheet, add a link to it in the `<head>` section of the HTML page:

```
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="styles.css">
</head>
<body>

<h1>I am a Heading in blue</h1>
<p>I am a regular paragraph.</p>
<p id="info"> I have coloured background.</p>
<p class="blueFont" > I should be in red </p>
</body>
</html>
````
Here is how the "styles.css" looks:
```

h1 {
    color: blue;
}

.blueFont{
color: red;
}

#info{
background-color: yellow;
}

````


> Exercise: 
*  Different Selectors in CSS
```
<!DOCTYPE html>
<html>
   <head>
      <title>This is the title</title>
      <style>
      [placeholder]{   // changes the input fields css  // attribute selector- type #1 ([])
      	color:blue;
      	padding: 1rem;
      }
      ::placeholder{
      	color : red;             //changes the placeholder's css // attribute selector- type #2 (::)
      	padding:;
      }
      #submit:hover{
      	font-size: 20px;	//pseudo Class (:)
      }


  </style>
   </head>	
   <body>
      <h1>This is a heading</h1>
      <p placeholder="kuch b">Content goes here.....</p>
      
      <input placeholder="1st">
      <input >
      <input placeholder="2nd">
      <input placeholder="3rd">
      <input>
      <input />
      <input type="text" />
      <input type="submit" id="submit" value="Click me!"/>

   </body>	
</html>
````

* For typing text 👍 
```
<!DOCTYPE html>
<html>
<body>

<h1> Challenge Accepted?</h1>

<button onclick="typeWriter()">Yes</button>      


<p id="demo"></p>

<script>
var i = 0;
var txt = 'Hey, Come on! Show me if you can type faster than me :-)';
var speed = 60;


function typeWriter() {
  if (i < txt.length) {
    document.getElementById("demo").innerHTML += txt.charAt(i);
    i++;
    setTimeout(typeWriter, speed);
  }
}

</script>

</body>
</html>

````

