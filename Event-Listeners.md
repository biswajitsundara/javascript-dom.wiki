## Add event listeners
<pre>
&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;body&gt;

&lt;h1&gt;Add Event Listeners&lt;/h1&gt;

  &lt;label for="fname"&gt;First name:&lt;/label&gt;
  &lt;input type="text" id="fname" name="fname"&gt;&lt;br&gt;&lt;br&gt;
  &lt;label for="lname"&gt;Last name:&lt;/label&gt;
  &lt;input type="text" id="lname" name="lname"&gt;&lt;br&gt;&lt;br&gt;
  &lt;input type="submit" value="Submit"&gt;


&lt;p&gt;Enter data in the input box and press enter&lt;/p&gt;

&lt;script&gt;
const inputField = document.getElementById('fname')
inputField.addEventListener("keyup", ({ key}) =&gt; {
   if(key == 'Enter'){
      alert ('hello');
    }
})
&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;
</pre>
