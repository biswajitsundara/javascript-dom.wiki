## Dynamic Form
```html
<html>
  <style>
    .mystyle {
      color: red;
    }
  </style>

  <body>
    <script type="text/javascript">
      let newElement = document.createElement("form");
      let usernamelbl = document.createElement("label");
      let username = document.createElement("input");
      usernamelbl.innerText = "User Name";
      usernamelbl.classList.add("mystyle");
      newElement.appendChild(usernamelbl);
      newElement.appendChild(username);
      document.body.appendChild(newElement);
      console.dir(newElement);
    </script>
  </body>
</html>
```

* https://www.youtube.com/watch?v=VW8kNAous88&list=PLVvjrrRCBy2JS8__NYlhPeaoNz2p1aPEN
* https://toolsnull.com/code-solution/how-to-create-dynamic-form-fields-in-javascript
