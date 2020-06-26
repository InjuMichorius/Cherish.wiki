## Animation register/login page
![input](https://user-images.githubusercontent.com/55750126/74418320-7ec9fd00-4e48-11ea-8cc7-1f132da38b87.gif)

For the register/login page I wanted to create a animation I have seen before and found very useful (UX-wise). I wanted to merch the placeholder and label by using an animation when the user clicks an input. I tried it myself at first but I used [this video](https://www.youtube.com/watch?v=IxRJ8vplzAo&t=902s) after a couple fails.
```css
/*After cannot be used on the input, because you cannot add content to an input*/
.invoer-veld .labelAnimation::after{
    content: "";
    position: absolute;
    left: 0px;
    bottom: -1px;
    height: 100%;
    width: 100%;
    border-bottom: 3px solid blueviolet;
    width: 0%;
    transition: all 0.3s ease;
}

.invoer-veld input:focus + .labelAnimation::after, .invoer-veld input:valid + .labelAnimation::after{
    width: 100%;
}
```
This is a code snippet for the animation. In the video they use translateX to animate the bottom line. I changed this to width, because this made more sense to me, but also because i watched [this video](https://www.youtube.com/watch?v=N5EW4HnF6FU) about animations.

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