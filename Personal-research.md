# Animation register/login page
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

# Radio buttons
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

# Using CSS custom properties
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
Note that this doesn't work on Internet Explorer, so a fallback is a good idea. Using these CSS variables, you can also change them in javascript:
```js
window.addEventListener("load", e => {
    root.style.setProperty("--menuButtonDisplay", "block");
    root.style.setProperty("--lineDisplay", "block");

    ul.classList.toggle('nav-list')
})
```

# Add a tab icon
Since im already learning a lot of new things, I was also wondering how to implement a tab icon. Suprisingly this is the most easiest thing I've ever done in code. In the code below you can see I'm using the link element and I'm adding a href to the path of the image.
```html
<head>
    <link rel="shortcut icon" type="image/png" href="images/heart.svg">
    <title>Cherish</title>
</head>
```

# Sliding form
For the register/login page, I wanted to challenge myself and not go for the basic option. I wanted to try some css effects and also a bit of Javascript. I used [this video](https://www.youtube.com/watch?v=mUdo6w87rh4) to help create an awesome desktop version.

# Git
To link a file to your github repository, you first need to install Git. After you've succesfully installed Git, you need to initialize the file you're using. You can than add the files to some kind of qeue. It's a good idea to include a commit message. This allows you to see the history in github and documents the changes you've made. After this you can push the file to github.
```cmd
git init
git add .
git commit -m "This field contains a string about changes you've made"
git status //optional
git push
```


# Linter research
A linter is a program that checks if you've written correct code. Some linters are configurable, which means you can choose what 'rules' it has. People use a linter to validate their code, but it can also be used in a team. This way you make sure everyone uses the same rules and styles.For example, you can install ESlint by typing npm install -g ESlint in your terminal. After you've done that, go to VScode and hold crtl + shift + p. Then choose create configuration. It will ask you a few questions and create a file called eslintrc.js.
```js
module.exports = {
    "env": {
        "browser": true,
        "commonjs": true,
        "es6": true,
        "node": true
    },
    "extends": "eslint:recommended",
    "parserOptions": {
        "ecmaVersion": 2018,
        "sourceType": "module"
    },
    "rules": {
        "indent": [
            "error",
            "tab"
        ],
        "linebreak-style": [
            "error",
            "unix"
        ],
        "quotes": [
            "error",
            "single"
        ],
        "semi": [
            "error",
            "always"
        ]
    }
};
```

# Github flow
**Creating branches**

When you create a branch in your project, you're creating an environment where you can do whatever you want. And it won't affect the master branch! This is handy because you can create branches to fix things or add things wihtout having to worry about breaking the master. It's a good practise to give your branches logic names like adding-likes or fixing-remember-password.

**Adding commits**
When you've created a branch it's time to add your code. Everytime you add, delete or edit a file you are making a commit, which means you should add a message. In this message you explain the changes you've made. This way you can go back in commit history to see where something was added and when something went wrong. It's also handy for other programmers to see what you've done and why.

**Opening pull request**
When you're opening up a pull request, people can look at your code to understand the general idea or help you with any errors. You can also ask for feedback.

**Merge**
Now that you've writen perfect code that has been checked it's time to add it to the masterbranch.

# How to Write a Git Commit Message
**Seven rules**
1. Separate subject from body with a blank line
2. Limit the subject line to 50 characters
3. Capitalize the subject line
4. Do not end the subject line with a period
5. Use the imperative mood in the subject line
6. Wrap the body at 72 characters
7. Use the body to explain what and why vs. how

It is a good idea to type the most important changes in one sentence above and put details beneath it. Don't write too much text, rather make more commits to your project Make the first letter of the message capitalized Don't end the message with a dot. You only have 50 characters! Write the message as if you're giving command. Only the neccesary.

## Bronnen
* Traversy Media. (2019, 17 april). Sliding Sign In & Sign Up Form. YouTube. https://www.youtube.com/watch?v=mUdo6w87rh4
* How To Create a Custom Checkbox and Radio Buttons. (2020, 28 juni). w3schools. https://www.w3schools.com/howto/howto_css_custom_checkbox.asp
* How to add a browser tab icon (favicon) for a website? (2011, 3 februari). Stack Overflow. https://stackoverflow.com/questions/4888377/how-to-add-a-browser-tab-icon-favicon-for-a-website
* CSS Variables - var() Function. (2017, 3 april). w3Schools. https://www.w3schools.com/css/css3_variables.asp
* Colt Steele. (2019, 15 maart). The Only 2 CSS Properties You Should Animate *. YouTube. https://www.youtube.com/watch?v=N5EW4HnF6FU
* Chris Coyier, C. (2018, 12 september). Updating a css variable with Javascript. Css tricks. https://css-tricks.com/updating-a-css-variable-with-javascript/