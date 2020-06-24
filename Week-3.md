# Week 3
## eloquent Javascript Chapter 15
Some programs work with direct user input, such as mouse and keyboard actions. It comes in real time, and the program is expected to respond to it as it happens. To be able to react to keypresses, you would have to constantly read the key’s state so that you’d catch it before it’s released again.

A solution to this would be putting the keypress in a queue. A program can then check for new events and react. 

An even better solution would be to actively notify our code when an event occurs.
```html
<p>Click this document to activate the handler.</p>
<script>
  window.addEventListener("click", () => {
    console.log("You knocked?");
  });
</script>
```
When a key on the keyboard is pressed, your browser fires a "keydown" event. When it is released, you get a "keyup" event.
```html
<p>This page turns violet when you hold the V key.</p>
<script>
  window.addEventListener("keydown", event => {
    if (event.key == "v") {
      document.body.style.background = "violet";
    }
  });
  window.addEventListener("keyup", event => {
    if (event.key == "v") {
      document.body.style.background = "";
    }
  });
</script>
```
Scrolling can be detected with the "scroll" event, and focus changes can be detected with the "focus" and "blur" events. When the document finishes loading, a "load" event fires on the window.
```html
<p>Name: <input type="text" data-help="Your full name"></p>
<p>Age: <input type="text" data-help="Your age in years"></p>
<p id="help"></p>

<script>
  let help = document.querySelector("#help");
  let fields = document.querySelectorAll("input");
  for (let field of Array.from(fields)) {
    field.addEventListener("focus", event => {
      let text = event.target.getAttribute("data-help");
      help.textContent = text;
    });
    field.addEventListener("blur", event => {
      help.textContent = "";
    });
  }
</script>
```
[Bron](https://eloquentjavascript.net/15_event.html)

## eloquent Javascript Chapter 18
If you type eloquentjavascript.net/18_http.html into your browser’s address bar, the browser first look up the address of the server and tries to open a TCP connection to it. If the server exists and accepts the connection, the browser might send something like this:

```cmd
GET /18_http.html HTTP/1.1
Host: eloquentjavascript.net
User-Agent: Your browser's name
```
The server will probably respond with something like
```cmd
HTTP/1.1 200 OK
Content-Length: 65585
Content-Type: text/html
Last-Modified: Mon, 08 Jan 2018 10:29:45 GMT

<!doctype html>
... the rest of the document
```
The interface through which browser JavaScript can make HTTP requests is called fetch. Since it is relatively new, it conveniently uses promises (which is rare for browser interfaces).
```js
fetch("example/data.txt").then(response => {
  console.log(response.status);
  // → 200
  console.log(response.headers.get("Content-Type"));
  // → text/plain
});
```

[Bron](https://eloquentjavascript.net/18_http.html)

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