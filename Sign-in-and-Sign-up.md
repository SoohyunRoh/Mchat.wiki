This app needs user accounts because each user needs to be identified.<br>
So, I made screens to log in, sign up, email verifying and log out.<Br>

## Sign in<br>

<TABLE>
<TR>
<TD>
<img src="https://github.com/SoohyunRoh/mchat/blob/master/screenshot/local-loginModal.jpg" width="300px" />
</TD>
<TD>
Login screen asks for email and password, and optionally a nickname. <Br>
If user inputs nickname and clicks the sign up button, the app sends a verification number to the user's email.<br><br>
</TD>
</TR>
</table>

* I will show how to communicate between Angular Ajax <-> Spring controller <-> Mybatis
<Br>

[controller.js](https://github.com/SoohyunRoh/mchat/blob/master/webapp/WEB-INF/views/js/controller.js)

```javascript
$http({
	method: 'POST',
	url: 'loginRequest',
	data: {
		email: $scope.email,
		password: $scope.password
	}
}).then(
	function(response){
		if(response.data.result != "-1"){
			$scope.loadingData(response.data.result);
			$('#loginModal').modal('close');
		}else{
			Materialize.toast('Invalid user information.Try again.', 4000, 'red');
	}
},
	function(response){
		alert("fail:"+response);
	}
);
```

In this AJAX code in angularJS style, send login information to loginRequest at server.
<br>


[controller/LoginController.java](https://github.com/SoohyunRoh/mchat/blob/master/java/com/project/myapp/controller/LoginController.java)
```java
/**This method map to loginRequest and request methos is POST.
 * Also, this methos throws JSON, IO, SQL Exceptions.
 * Generally, method what mapped for client request returns Model or ModelAndView for return.
 * But caller is angular style ajax and it can get header what contains JSON object.
 * So, this method doesn't return any model type, but write message to HttpServletResponse object **/

@RequestMapping(value={"loginRequest"}, method={org.springframework.web.bind.annotation.RequestMethod.POST, RequestMethod.HEAD})
	public void loginRequest(HttpSession session, HttpServletRequest request, HttpServletResponse response) throws JSONException, IOException, SQLException{
	
	//Get parameter from HttpServletRequest.
	//Also, angular style ajax send JSON type data. So, it needs to interpret data.
	StringBuilder sb = new StringBuilder();
	BufferedReader br = request.getReader();
	String str = null;
	while ((str = br.readLine()) != null) {
            sb.append(str);
        }

	    
	JSONObject jsonRequest = new JSONObject(sb.toString());
	String email = jsonRequest.getString("email");
	String password = jsonRequest.getString("password");
	    
	//HashMap object for send parameter to loginService that contains MyBatis Login query.
	HashMap query = new HashMap();
	query.put("email", email);
	query.put("password", password);
	  
	String result = null;
	result = this.loginService.loginRequest(query);

	JSONObject jsonResponse = new JSONObject();
	if(result != null && !result.equals("")){
		jsonResponse.put("result", result);
	    	session.setAttribute("pid", result);
	} else {
	    	jsonResponse.put("result", -1);		//login fail
	}


	logger.info("LOGIN STATUS- [pid:{}, session:{} ]", result, session.getId());	//Log4J
	response.setContentType("application/json");
	response.getWriter().print(jsonResponse); 
	//Finally, this method return result data into HttpServletResponse.
}
```


```java
result = this.loginService.loginRequest(query); //In the controller calls this
```
[service/LoginService.java](https://github.com/SoohyunRoh/mchat/blob/master/java/com/project/myapp/service/LoginService.java)<br>

```java
public abstract interface LoginService {
	
	/**
	 * loginRequest
	 * @param param (email, password)
	 * @return String (PID)
	 * @throws SQLException
	 */
	public abstract String loginRequest(HashMap param) throws SQLException;
```

[serviceImplement/LoginServiceImplement.java](https://github.com/SoohyunRoh/mchat/blob/master/java/com/project/myapp/serviceImplement/LoginServiceImplement.java)

And LoginServiceImplement implements LoginService for call MyBatis XML Document that contains login query.

```java
@Repository
public class LoginServiceImplement implements LoginService {
	@Autowired
	private SqlSession query;

	public String loginRequest(HashMap in) throws SQLException {
		//I use selectOne(String, String) method because loginRequest query should return one row.
		String result = (String)this.query.selectOne("login.loginRequest", in);
		return result;
	}
```

<br>
And selectOne at SqlSession finds loginRequest query at login namespace<Br>

[context-mapper.xml](https://github.com/SoohyunRoh/mchat/blob/master/resources/config/spring/context-mapper.xml)<br>

Below code means "you can find query file (*.xml) under any name folder (/**) under mapper folder (/mapper)"<br>

```xml
	<bean id="sqlSession" class="org.mybatis.spring.SqlSessionFactoryBean">
		<property name="dataSource" ref="dataSource" />
		<property name="mapperLocations" value="classpath:/mapper/**/*.xml" />
	</bean>
```

[login.xml](https://github.com/SoohyunRoh/mchat/blob/master/resources/mapper/login.xml)<br>

```xml
<mapper namespace="login"> <!-- this file contains mapper tag with namespace propertie -->

	<select id="loginRequest" parameterType="hashMap" resultType="java.lang.String">
		SELECT	U.PID RESULT
		FROM	USER U
		WHERE	U.EMAIL = #{email}
		AND	CAST(aes_decrypt(unhex(U.PASSWORD), md5('54263')) AS CHAR) = #{password}
	</select>
	<!-- MyBatis query. It uses OGNL Expression -->
```
<br><br>

## Sign up <Br>

<table>
<tr>
<td>
<img src="https://github.com/SoohyunRoh/mchat/blob/master/screenshot/local-signUp.jpg" width="300px">
</td>
<td>
User clicks sign up button with a new nickname, app shows this screen before sending the verification email.<bR>
I'm going to explain how to send email only.
</td>
</tr>
</TABLE>

The controller creates 4 digit number and calls query to insert verification number to VERIFY TABLE.

```java
//CREATE RANDOM NUMBER -> VERTIFY NUMBER
    		String vertifyString = String.format("%04d", rand.nextInt(9999) + 1);
```

```java
int insertResult = this.loginService.insertVertifyNumber(query);
```

And send email<Br>
I found a code from StackOverflow and change a little<Br>
It needs to import javax.mail.<br>
As you can see on Maven pom.xml, I wrote dependency for get a mail api<br>

```xml
		<dependency>
			<groupId>javax.mail</groupId>
			<artifactId>javax.mail-api</artifactId>
			<version>1.6.0</version>
		</dependency>
```

``` java
public boolean mailSender(String mailAddress, String digit) throws AddressException, MessagingException{
		
	String subject = "[Mchat]Vertification Number";
	StringBuilder body = new StringBuilder();
	body.append("Welcome to Mchat.<br>This is personal verification mail.<br> Please input below 4 digit number to Mchat vertification.<Br>");
	body.append("<br><H1>").append(digit).append("</h1><br>");

	//Gmail account
	final String username = "sroh79@gmail.com";		//Private Information
	final String password = "**********";			//Private Information

	Properties props = new Properties();
	props.put("mail.smtp.auth", "true");
	props.put("mail.smtp.starttls.enable", "true");
	props.put("mail.smtp.host", "smtp.gmail.com");
	props.put("mail.smtp.port", "587");

	//Create session for mail authenticator
	Session session = Session.getInstance(props, new javax.mail.Authenticator() {
		protected PasswordAuthentication getPasswordAuthentication() {
			return new PasswordAuthentication(username, password);
		}
	});

	try {
		Message message = new MimeMessage(session);
		message.setFrom(new InternetAddress(username));
		message.setRecipients(Message.RecipientType.TO, InternetAddress.parse(mailAddress));
		message.setSubject(subject);
		message.setContent(body.toString(), "text/html");
			
		//Send email
		Transport.send(message);
	} catch (MessagingException e) {
		throw new RuntimeException(e);
	}
	return true;
}
```

If you can see this email, it works.<BR>
<img src="https://github.com/SoohyunRoh/mchat/blob/master/screenshot/local-vertificationMail.jpg" width="300px" />
<br>Finally, the app issues the user account and returns the PID (user primary key), and moves to main screen.<br>
See the next article.
