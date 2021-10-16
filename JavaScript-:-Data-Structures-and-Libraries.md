# Data Structures and Libraries

## Libraries
### Document Object Model <sup>[#](#f#)</sup>
Document Object Model (DOM) is the object representation of data that compromises the content  of a document on the web. It represents the document as nodes and objects.

```JavaScript
/* Example of JS */

/* This Example gets all the content within <p> tags of the page */
const paragraphs = document.querySelectorAll("p");
alert(paragraphs[0].nodeName)
```

### Accessing DOM
Use JavaScript text in the HTML file within the `<script>` tags. 

```HTML
<!-- Example of using JS in HTML -->

<!--
	This example will print 'Print' in the terminal when the page is loaded.	
-->

<html>
	<script>
		<body onload="console.log('Print');">;
	</script>
</html>
```

### React.js <sup>[#](#f#)</sup>
It is a tool created by Facebook. It is a User Interface (UI) library, for users to build UIs using JS to make a webpage more interactive. 
<br>
React elements are built around a single HTML element. 

> :bulb: Hint: React Elements are Immutable. To change an element you need to render the new element each time. 

FORMAT : `ReactDOM.render(element, document.getElementById("element id"));`

### Babel <sup>[#](#f#)</sup>
It is a JS compiler that translate markup or programming languages into JS. 

```HTML
<!-- Example of using react in html file -->

<div id="example">Hello World!</div>

<!--
Within this script, it will get the substitute the content within
the div above with the new text of "Hello {name} <-- insert name"
and since it has the <h1> tags it will be bold
-->
<script type="text/babel">
        const name = "name";
        ReactDOM.render(
	        <h1>Hello {name} </h1>, document.getElementById("example"));
</script>

<!-- Another way to render components -->
<!-- This is a JS fucntion -->
function welcome(message) {
	return <h1> Hello {message.content} </h1>;
}

<!-- To render the content from the function above -->
ReactDOM.render(<welcome content="Elliot"/>, document.getElementById("example"));
```

---
# References
<a name = "f#">#</a> : [Document Object Model](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction "More on Document Object Model")
<br>
<a name = "f#">#</a> : [React.js](https://www.w3schools.com/whatis/whatis_react.asp "More on React JS")
<br>
<a name = "f#">#</a> : [Babel](https://babeljs.io/docs/en/ "More on Babel")
