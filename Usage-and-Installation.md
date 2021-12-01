To add terminal.js to your project, simply add the JavaScript and CSS files to your project, and link to them like this: 
```html
  <link rel="stylesheet" href="path-to/main.css" />
  <link rel="stylesheet" href="path-to/main-extra.css">
  <script src="https://kit.fontawesome.com/3f2db6afb6.js" crossorigin="anonymous"></script>
  <script src="path-to/terminal.js"></script>
  <script type="application/javascript" src="https://api.ipify.org?format=jsonp&callback=getIP"></script>
```

Then, create a fake window and add this code to it (make sure you use the <div> tag): 
```html
  <div class="terminal_window" autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false">
        <div class="terminal-line">
          <span class="success">➜</span>
          <span class="directory">~</span>
          <span class="user-input" id="userInput"></span>
          <span class="line anim-typewriter"></span>
          <input type="text" id="dummyKeyboard" class="dummy-keyboard" />
        </div>
      </div>
```