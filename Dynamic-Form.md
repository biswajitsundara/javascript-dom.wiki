## Dynamic Form
<pre>
&lt;html&gt;
&lt;style&gt;
.mystyle{
  color:red;
}
&lt;/style&gt;

&lt;body&gt;
&lt;script type="text/javascript"&gt;
let newElement = document.createElement('form');
let usernamelbl = document.createElement('label');
let username = document.createElement('input');
usernamelbl.innerText="User Name" 
usernamelbl.classList.add("mystyle");
newElement.appendChild(usernamelbl);
newElement.appendChild(username);
document.body.appendChild(newElement);
console.dir(newElement);
&lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;
</pre>

* https://www.youtube.com/watch?v=VW8kNAous88&list=PLVvjrrRCBy2JS8__NYlhPeaoNz2p1aPEN
* https://toolsnull.com/code-solution/how-to-create-dynamic-form-fields-in-javascript
