## Websocket in this app


This app use websocket for communicate with server and client. <br>
I use maven for build the project, so I added dependency at pom.xml for using websocket.<Br>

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
Also, I create beans at servlet-context.xml for deploy websocket handler<Br>

### [servlet-context.xml](https://github.com/SoohyunRoh/mchat/blob/master/webapp/WEB-INF/spring/appServlet/servlet-context.xml)

```xml
<websocket:handlers>
	<websocket:mapping path="/websocket/ws.do" handler="wsHandler"/>
</websocket:handlers>
<beans:bean id="wsHandler" class="com.project.myapp.websocket.SocketHandler"/>
```

And create java class at class path at "wsHandler" bean.

[See source file](https://github.com/SoohyunRoh/mchat/blob/master/java/com/project/myapp/websocket/SocketHandler.java)

<Br>
This class have some overrides method from parents class TextWebSocketHandler.
<br><br>

__without access modifier, return type and throw exception__
```

afterConnectionClosed(WebSocketSession session, CloseStatus status)
afterConnectionEstablished(WebSocketSession session)
handleMessage(WebSocketSession session, WebSocketMessage<?> message)
handleTransportError(WebSocketSession session, Throwable exception)
supportsPartialMessages()
afterPropertiesSet()
```
 
I did put a code below as private member variable.

```
private HashMap<WebSocketSession, String> sessionSet = new HashMap<WebSocketSession, String>();
private NavigableMap<String, WebSocketSession> pidSet = new TreeMap<String, WebSocketSession>();
	
```

sessionSet for regist session. It can search user id by session<br>
pidSet is NavigableMap that implements TreeMap. This Map can search session by pid.<Br>
<Br>

If user send message to server, websocket listener catch that and process message at handleMessage method.
This method analysis message that consist of JSON.
