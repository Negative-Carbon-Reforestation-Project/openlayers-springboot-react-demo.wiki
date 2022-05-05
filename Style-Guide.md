## HTML
<br>

Use [semantic elements](https://www.w3schools.com/html/html5_semantic_elements.asp) when possible instead of `<div>` and follow good identation styles.

For example:

```
// Poor
<p><a href="/"/>Click to find out more</a></p>

// Better
<p>
    <a href="/">Click to find out more</a>
</p>
```

To speed up your workflow in HTML, I recommend [Emmet](https://docs.emmet.io/cheat-sheet/) (which should be included in your IDE). The code above could have been typed with this shorthand:

``p > a[href="/"]{Click here to find out more}`` 

<br>

## CSS
<br>

Stylesheets go inside ``src/client/src/styles`` and they are broken down into the following folders (which are also mirrored in the React folders):

`base/` represent styles for the base HTML5 elements

`components/` represent styles for new React components and are further divided into sub folders

&ensp; `components/base` represent styles for the components found in `src/client/src/components/base` that may be shared throughout the web app

&ensp; `components/controls` represent styles for the components found in `src/client/src/components/controls` that represent map controls

&ensp; `components/map` represent styles for the components found in `src/client/src/components/map` that represent map items

&ensp; `components/pages` represent styles for the components found in `src/client/src/components/page` that represent pages on the web app

&ensp; `components/overlays` represent styles for the components found in `src/client/src/components/overlays` that represent overlays for the map

&ensp; `components/utils` represent styles for the components found in `src/client/src/components/utils` that represent helpers that may be used in other components

`layout/` represents styles for containers

`themes/` represent the different color schemes (currently we support dark only)

*Forwarding* is used to aggregate the styles into `main.css` in the root of the styles folder. If you add a stylesheet to the components folder, make sure you mark it for forwarding by adding an import statement for the stylesheet in the `all.css` for its folder.


**Debugging CSS**

To debug your css, you can use the dev tools on your browser.

<br>

### Here are some syntax guidelines:
<br>

**Use Allman Bracing for CSS**

```
.class 
{

}
```

<br>


**When relevant, use a global variable defined in `styles/base/_variables.css`**

For example if you wanted to add a margin rule such as
`margin: 20px`, you can use `margin: var(--margin-large)`.

If you wanted a specific margin such as 25px, you could do `margin: calc(--margin-large + .3125rem)`

There are variables for colors, font-sizes, layouts, and more.

<br>

**Use appropriate units**

Use px (pixels) when you don't want things to scale such as images

Use rem (root em) when you want things to scale.

If you want to find an equivalent px value in rem, 1 px = .0625 rem.

<br>

**Naming**

Use kebab casing for selectors. For example:

```
.what-a-really-long-name
{

}
```

## JavaScript + React.JS
<br>

To run the app in development mode, navigate to `src/main/client/` and then use `npm start`. This will open in localhost:3000 by default 

To run the app in production mode, run `mvn install` and start the Spring Boot app by navigating to `src/main/java/` and running Application.java. This will open in localhost:8082


### Here are some syntax guidelines for JavaScript and React:
<br>

**Use K&R Bracing**

Allman bracing was for CSS, use K&R for JavaScript:

```
const printMessage = (message) => {

}
```
<br>

**Use function / lambda expressions**

These two function blocks are equivalent, use the latter.

```
function printMessage(message){
    console.log(message);
}
```

```
// Braces are needed when you need multiple lines of code, for one line it's not required but this is more readable. 
const printMessage = (message) => {
    console.log(message);
}
```

<br>

**Naming**

Use camelCasing for variables and methods, and PascalCasing for components / React modules (files that have React components).

<br>


**Use documentation comments for methods and components you write**

Instead of inline comments, use documentation comments by doing ``/**`` and then enter to expand it in your environment.

<br>

**Use Object / Array Destructuring when applicable**

For example, if your React component takes in parameters:

```
<MyComponent firstParam="someValue"/>


const MyComponent = (props) => {
    console.log(props.firstParam) // Prints someValue
    ...
}

const MyComponent = ({firstParam}) => {
    console.log(firstParam) // Prints someValue
    ...
}
```

<br>

### Some quick details about React:
<br>

You're going to be using three hooks most of the time: ``useState``, ``useRef`` and ``useEffect``. 

Here's a reference: https://www.w3schools.com/react/react_hooks.asp

<br>

**Accessing the OpenLayers Map**

To access the OpenLayers map use this hook (this isn't on the reference, it's a Redux thing)

` const map = useSelector((state) => state.maps.value.map) `

<br>

Here's the reference to the OpenLayers API: https://openlayers.org/en/latest/apidoc/


<br>

## Pull Requests

<br>

Make a pull request to merge into the `prototype-v2` branch so that it can be reviewed and accepted / denied. Please do not push unreviewed code to main or to each others branches






