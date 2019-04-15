# Introduction To HTML & CSS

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
<!DOCTYPE html>
<html>
<head>
</head>
<body>
<!-- inline CSS -->
<h2 style="color:blue;">This Heading got its style from inline css</h2>
</body>
</html>
````

> **Internal** - by using a `<style>` element in the` <head>` section.
```
<!DOCTYPE html>
<html>
<head>
	<!-- Internal CSS using Style tag -->
<style>
     body {background-color: powderblue;}
</style>
</head>
<body>
	<p> The body is getting its background color from internal css</p>
</body>
</html>
````

> **External** - by using an external CSS file. To use an external style sheet, add a link to it in the `<head>` section of the HTML page:

```
<!DOCTYPE html>
<html>
<head>
<!-- External CSS - Importing withing <style> -->
<style type="text/css">
     @import url("css/style1.css");
</style>

<!-- External CSS using link and href -->
<link rel="stylesheet" href="css/style2.css">

</head>
<body>
<h1>This Heading is using imported external css</h1>
<p>This paragraph is using linked external css</p>
</body>
</html>
````
Here is how the "style1.css" looks:
```

h1{
	color: green;
}

````
Here is how the "style2.css" looks:
```
p{
	color: red;
}
````

> Exercise: 
*  Display the list items as inline elements.
```
<!DOCTYPE html>
<html>
<head>
<style>

</style>
</head>
<body>

<h1>This is a Heading</h1>

<ul>
  <li>Apple</li>
  <li>Orange</li>
  <li>Pear</li>
</ul>

</body>
</html>
````
*  Set the background color of <input> elements that are in focus (clicked or active), to "lightblue".
```
<!DOCTYPE html>
<html>
<head>
<style>

</style>
</head>
<body>

<form action="/action_page.php" method="get">
  First name: <input type="text" name="fname"><br>
  Last name: <input type="text" name="lname"><br>
  <input type="submit" value="Submit">
</form>

</body>
</html>

````