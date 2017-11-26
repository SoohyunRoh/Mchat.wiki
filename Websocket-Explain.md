## Websocket in this app


This app uses websockets for communicating with the server and client. <br>
I used Maven to build the project, so I added dependency at pom.xml for using websockets.<Br>

<Br>

### [pom.xml](https://github.com/SoohyunRoh/mchat/blob/master/pom.xml)

```xml
<dependency>
	<groupId>org.springframework</groupId>
	<artifactId>spring-websocket</artifactId>
	<version>${org.springframework-version}</version>
</dependency>
```

<BR>
Also, I created beans at servlet-context.xml for deploying a websocket handler<Br>

### [servlet-context.xml](https://github.com/SoohyunRoh/mchat/blob/master/webapp/WEB-INF/spring/appServlet/servlet-context.xml)

```xml
<websocket:handlers>
	<websocket:mapping path="/websocket/ws.do" handler="wsHandler"/>
</websocket:handlers>
<beans:bean id="wsHandler" class="com.project.myapp.websocket.SocketHandler"/>
```

And create a java class at class path at "wsHandler" bean.

<br>

### [SocketHandler.java](https://github.com/SoohyunRoh/mchat/blob/master/java/com/project/myapp/websocket/SocketHandler.java)

This class contains some override methods from parents class TextWebSocketHandler.

```java
afterConnectionClosed(WebSocketSession session, CloseStatus status)
afterConnectionEstablished(WebSocketSession session)
handleMessage(WebSocketSession session, WebSocketMessage<?> message)
handleTransportError(WebSocketSession session, Throwable exception)
supportsPartialMessages()
afterPropertiesSet()
```
 
I included the code below as private member variables.

```java
private HashMap<WebSocketSession, String> sessionSet = new HashMap<WebSocketSession, String>();
private NavigableMap<String, WebSocketSession> pidSet = new TreeMap<String, WebSocketSession>();
	
```

sessionSet for regist session. It can search user ID's by session<br>
pidSet is NavigableMap that implements TreeMap. This Map can search sessions by pid.<Br>
<Br>

If the user sends a message to the server, WebSocket listener catches that and processes the message at handleMessage method.
This method analyses messages that consist of JSON.

Other methods what throws SQLException call SocketService. 
socketServiceImplement.java implements SocketService and that calls MyBatis Elements that are mapped with XML SQL document.

If the user sends a message to a friend, that message has to be inserted into the CHAT_HISTORY table.
After that, message is sent to the friend's session. The pidSet, NavigableMap, contains friend session if the friend is logged on. 

```java
if(pidSet.containsKey(fpid)){
	String chatSeq = this.socketService.insertChatMessage(query);
	tempSend.put("CODE", "B20");	//Send chat message to friend
	tempSend.put("FPID", pid);
	tempSend.put("MESSAGE", message);
	tempSend.put("CHATSEQ", chatSeq);
	sendJSONMessageToSession(fpid, tempSend);
} else {
	tempSend.put("CODE", "E01");	//Friend has been log off
	tempSend.put("FPID", fpid);
	sendJSONMessageToSession(pid, tempSend);
}
```

* NavigableMap based on balanced tree (especially, red-black tree)


<br>
<br>

### [controller.js](https://github.com/SoohyunRoh/mchat/blob/master/webapp/WEB-INF/views/js/controller.js)
AgularJS factory for websocket.<br>
Partially, I referenced it from one of StackoverFlow article. 

```javascript
app.factory('socket', function(){
	var stack = [];
	var onmessageDefer;
	
	//WebSocket Uri on Amazon AWS instance
	//var wsUri = "ws://mychat.us-east-2.elasticbeanstalk.com/websocket/ws.do";
	
	//Localhost
	var wsUri = "ws://localhost:8080/myapp/websocket/ws.do";
	
	var socket = {
		ws: new WebSocket(wsUri),
		send: function(data){
			data = JSON.stringify(data);
			if(socket.ws.readyState == 1){
				socket.ws.send(data);
			} else {
				stack.push(data);
			}
		},
		onmessage: function(callback){
			if(socket.ws.readyState == 1){
				socket.ws.onmessage = callback;
			} else {
				onmessageDefer = callback;
			}
		}
	};
	socket.ws.onopen = function(event){
		for(i in stack){
			socket.ws.send(stack[i]);
		}
		stack = [];
		if(onmessageDefer){
			socket.ws.onmessage = onmessageDefer;
			onmessageDefer = null;
		}
	};
	return socket;
});
```

Other javascript functions will be introduced by other articles.