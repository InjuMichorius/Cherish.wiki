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