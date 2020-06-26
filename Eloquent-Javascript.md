## eloquent Javascript Chapter 13

_Hypertext Transfer Protocol_ (HTTP) is a protocol for retrieving named resources (chunks of information, such as web pages or pictures).

The _Transmission Control Protocol_ (TCP) is a protocol that addresses this problem. All Internet-connected devices “speak” it, and most communication on the Internet is built on top of it.

protocol [http://] server [eloquentjavascript.net] path [/13_browser.html]


_encrypted _HTTP starts with HTTP**S**

Machines connected to the Internet get an _IP address_, which is a number that can be used to send messages to that machine, and looks something like 149.210.142.219 or 2001:4860:4860::8888. 

_Stukjes tekst van de website eloquentjavascript.net_
[eloquentjavascript.net](https://eloquentjavascript.net/13_browser.html)

[Bron](https://eloquentjavascript.net/13_browser.html)

## eloquent Javascript Chapter 14
We call a data structure a tree when it has a branching structure, has no cycles (a node may not contain itself, directly or indirectly), and has a single, well-defined root. In the case of the DOM, document.documentElement serves as the root.

![githubwiki](https://user-images.githubusercontent.com/55750126/74314885-946ef200-4d76-11ea-83d8-d2898ae1b30c.jpg)
![githubwiki1](https://user-images.githubusercontent.com/55750126/74314887-95078880-4d76-11ea-9159-0ace684c046c.jpg)

Given a string, createTextNode gives us a text node that we can insert into the document to make it show up on the screen.

```css
<p data-classified="secret">The launch code is 00000000.</p>
<p data-classified="unclassified">I have two feet.</p>

<script>
  let paras = document.body.getElementsByTagName("p");
  for (let para of Array.from(paras)) {
    if (para.getAttribute("data-classified") == "secret") {
      para.remove();
    }
  }
</script>
'''


**Styling in JS**
```js
`<p><a href="#">Normal link</a></p>`
`<p><a href="#" style="color: green">Green link</a></p>`
```


**Positioning and animating**
```bash
<p style="text-align: center">
  <img src="img/cat.png" style="position: relative">
</p>
<script>
  let cat = document.querySelector("img");
  let angle = Math.PI / 2;
  function animate(time, lastTime) {
    if (lastTime != null) {
      angle += (time - lastTime) * 0.001;
    }
    cat.style.top = (Math.sin(angle) * 20) + "px";
    cat.style.left = (Math.cos(angle) * 200) + "px";
    requestAnimationFrame(newTime => animate(newTime, time));
  }
  requestAnimationFrame(animate);
</script>
```

[Bron](https://eloquentjavascript.net/14_dom.html)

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