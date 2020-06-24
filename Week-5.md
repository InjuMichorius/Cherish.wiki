# Week 5

## Radio buttons
For the registration page I only want the images to show, instead of an image with a radio button. To do this, i used [this source](https://stackoverflow.com/questions/17541614/use-images-instead-of-radio-buttons) from stackoverflow. I use this method for accesibility, since using display: none; on radio buttons causes a lot of trouble for screenreaders.
```css
/* HIDE RADIO */
[type=radio] { 
  position: absolute;
  opacity: 0;
  width: 0;
  height: 0;
}

/* IMAGE STYLES */
[type=radio] + img {
  cursor: pointer;
}

/* CHECKED STYLES */
[type=radio]:checked + img {
  outline: 2px solid #f00;
}
```

```html
<label>
  <input type="radio" name="test" value="small" checked>
  <img src="http://placehold.it/40x60/0bf/fff&text=A">
</label>

<label>
  <input type="radio" name="test" value="big">
  <img src="http://placehold.it/40x60/b0f/fff&text=B">
</label>
```