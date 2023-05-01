## Add event listeners
```js
<!DOCTYPE html>
<html>
  <body>
    <h1>Add Event Listeners</h1>

    <label for="fname">First name:</label>
    <input type="text" id="fname" name="fname" /><br /><br />
    <label for="lname">Last name:</label>
    <input type="text" id="lname" name="lname" /><br /><br />
    <input type="submit" value="Submit" />

    <p>Enter data in the input box and press enter</p>

    <script>
      const inputField = document.getElementById("fname");
      inputField.addEventListener("keyup", ({ key }) => {
        if (key == "Enter") {
          alert("hello");
        }
      });
    </script>
  </body>
</html>
```
