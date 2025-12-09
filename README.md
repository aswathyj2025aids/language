</style>
<style padding:30px;border:100px;border-color:blue;margin:50px;></style>
<forms>
<center>
<h2><b>LOGIN</b></h2>
<label><i>username<i></label>
<input type ="text" id="username" placeholder="enter your username" required><br>
<label>password</label>
<input type ="password" id="password" placeholder="enter your password" required><br>
<label>language</label><br>
<input type ="radio" id=language>english<br>
<input type="radio" id=language>tamil<br>
<input type="radio" id=language>malayalam<br>
</table>
<button onclick ="validate()">submit</button>
<center>
<p id="message">
<script>
function validate(){
var username=document.getElementById("username").value
var password=document.getElementById("password").value
var message=document.getElementById("message")
var pattern=/^[A-Za-z0-9]{3,10}$/;
function validate(){
if(username===""){
alert("username can't be empty");
else
message.InnerHTML("invalid username");
var language=document.getElementById("language").value
if(language==="tamil")
lang=en;
}
</script>
</body>
</head>
</html>
