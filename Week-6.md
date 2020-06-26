## Using CSS custom properties
To make my application more customizable I decided to use custom properties. This is how it works. First, you want to declare your variables.
```css
:root {
  --text-color: yellow;
}
```
After this you can call for this variable by typing the code below. You can also add a fallback color.
```css
h1.title {
    color: var(--text-color, orange);
}
```
Note that this doesn't work on Internet Explorer, so a fallback is a good idea.

[Bron](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)

## Add a tab icon
Since im already learning a lot of new things, I was also wondering how to implement a tab icon. Suprisingly this is the most easiest thing I've ever done in code. In the code below you can see I'm using the link element and I'm adding a href to the path of the image.
```html
<head>
    <link rel="shortcut icon" type="image/png" href="images/heart.svg">
    <title>Cherish</title>
</head>
```