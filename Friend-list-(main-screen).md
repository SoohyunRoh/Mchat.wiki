When user inputs valid user information, screen shows the picture on the left.<Br>
Both left and right screens are user's screens, and both users are friends with each other.<Br>

<img src="https://github.com/SoohyunRoh/mchat/blob/master/screenshot/local-makeFriendRelation.jpg" width="800px" /><br>

To accomplish this process, the app needs several steps below.<br>
1. Get user information from query through LoginController: User detail information, friend list that contains friend's detail information
2. If friend list is not empty, get login status of friends through WebSocket handler.
3. Send login status to the user and send **FRIEND LOGIN MESSAGE** to user's friend if they are not blocked by the user.
If user login success, friends will see this screen. (Or user can see it when their friend logs in)<br>
<img src="https://github.com/SoohyunRoh/mchat/blob/master/screenshot/local-loginMessageFriend.jpg" width="400px" /><br>
<br><br>

Controller and Angular-Ajax communication was explained [here](https://github.com/SoohyunRoh/mchat/wiki/Sign-in-and-Sign-up)<BR>
So, I focus on WebSocket communication.<br>

## Front
[controller.js](https://github.com/SoohyunRoh/mchat/blob/master/webapp/WEB-INF/views/js/controller.js)

```javascript
$scope.loadingData = function(pid){
		$http({
			method: 'POST',
			url: 'getUserInfo',
			data: {
				pid: pid
			}
		}).then(
			function(response){
				$scope.chatStorage.myStatus = response.data.myStatus;
				$scope.chatStorage.friendRequestList = response.data.friendRequestList;
				$scope.chatStorage.deletedFriendList = response.data.deletedFriendList;
				$scope.chatStorage.friendList = response.data.friendList;
				$scope.chatStorage.viewTab = 1;
				
				var data = {
					CODE:"A01",
					PID:pid
				};
				socket.send(data);
				
				var lastDate = new Date("2001-01-01");	//Before service
				var lastPid = 0;
				for(var i = 0; i < $scope.chatStorage.friendList.length; i++){
					var fObj = $scope.chatStorage.friendList[i];
					var obj = fObj.message;
					if(typeof obj != "undefined"){
						if(obj.length > 0){
							var chatDate = new Date(obj[obj.length - 1].datetime);
							if(lastDate < chatDate){
								lastPid = fObj.pid;
								lastDate = chatDate;
							}
						}
					}
				}
				$scope.chatStorage.showPID = lastPid;
			},
			function(response){
				alert("fail:"+response);
			}
		);
	}
```

In this code, you can see this part.

```javascript
var data = {
	CODE:"A01",
	PID:pid
	};
socket.send(data);
```

Data setting was almost completed. But DB Table doesn't know which friend is online or offline.<BR>
(Of course, if I put user's login information to DB, controller can get friend's detailed information from DB)<BR>

### WebSocket
[SocketHandler.java](https://github.com/SoohyunRoh/mchat/blob/master/java/com/project/myapp/websocket/SocketHandler.java)

```java
public class SocketHandler extends TextWebSocketHandler implements InitializingBean {
	private HashMap<WebSocketSession, String> sessionSet = new HashMap<WebSocketSession, String>();
	//For search user by PID
	private NavigableMap<String, WebSocketSession> pidSet = new TreeMap<String, WebSocketSession>();
	....
	....
	@Override
	public void handleMessage(WebSocketSession session, WebSocketMessage<?> message) throws Exception {
		super.handleMessage(session, message);
	
	....

		if(code.equals("A01")){					//A01: LOGIN
			pid = (String) jsonMain.get("PID");
			if(pidSet.containsKey(pid)){
				sessionSet.remove(pidSet.get(pid));
				pidSet.remove(pid);			//Remove duplicated session
			}
			sessionSet.remove(session);
			sessionSet.put(session, pid);
			pidSet.put(pid, session);			//Regist to sessionTree
			jsonMain = getAllLogonFriend(pid);		//INVOKE B01
			sendJSONMessageToSession(pid, jsonMain);
		}
	....
	}

	public JSONObject getAllLogonFriend(String pid) throws SQLException, JSONException{
		ArrayList<HashMap> friendList = this.socketService.getSimpleFriendList(pid);
		String fPid = null;
		String relation = null;
		JSONObject jsonMain = new JSONObject();
		JSONObject JSONFriend = null;
		JSONArray JSONFriendListArray = new JSONArray();
		JSONObject tempSend = null;
		
		for(HashMap ifriend : friendList){
			fPid = (String) ifriend.get("fpid");
			relation = (String) ifriend.get("relation");
			
			if(pidSet.containsKey(fPid) && !relation.equals("9")){
				JSONFriend = new JSONObject();
				JSONFriend.put("PID", fPid);
				JSONFriendListArray.put(JSONFriend);
				if(relation.equals("1")){
					tempSend = new JSONObject();
					tempSend.put("CODE", "B01");			//B01: friend logon
					tempSend.put("PID", pid);
					sendJSONMessageToSession(fPid, tempSend);
				}
			}
		}

		jsonMain.put("CODE","C01");
		jsonMain.put("LIST", JSONFriendListArray);
		this.logger.info("jsonMain:" + jsonMain.toString());
		return jsonMain;
	}


```

As you can see, this process send 2 messages, 'C01' and 'B01'.<br>
So, I attached a WebSocket code table that I designed for this app.<br>
See [here](https://github.com/SoohyunRoh/mchat/wiki/WebSocket-Code-table-for-mChat)
<br>

```java
ArrayList<HashMap> friendList = this.socketService.getSimpleFriendList(pid);
```

You can see this code at getAllLogonFriend.<br>
This method gets friend list that contains PID and friend's status only.<Br>

```java
for(HashMap ifriend : friendList){
	...
	if(pidSet.containsKey(fPid) && !relation.equals("9")){
		...
		if(relation.equals("1")){
			...
			sendJSONMessageToSession(fPid, tempSend);
			...
		...
		}
	}
}
```

This loop iterates frieldList and searches a friend at pidSet.

## Front (Receive data)
When server send B01 and C01 to the client, client processes that data as you can see from the below code.<Br>
<Br>

[controller.js](https://github.com/SoohyunRoh/mchat/blob/master/webapp/WEB-INF/views/js/controller.js)
```javascript
socket.onmessage(function(event) {
	var data = JSON.parse(event.data);
	var code = data.CODE;
	...
	...
	} else if(code == "B01") {	//Friend logon
		$scope.sockProcFriendLogon(data.PID);
		var idx = $scope.chatStorage.friendList.findIndex(function(item){
			return item.pid == data.PID;
		});
		
		if(idx > -1){
			var name = $scope.chatStorage.friendList[idx].name;
			Materialize.toast(name + ' has been login', 4000, 'green');
		}
	} 
	...
}
...
$scope.sockProcFriendLogon = function(fPid){
	var idx = $scope.chatStorage.friendList.findIndex(function(item){
		return item.pid == fPid;
	});
	if(idx > -1){
		$scope.chatStorage.friendList[idx].online = true;
	}
}
```

1. get a WebSocket event message and parse to JSON.
2. if 'CODE' in the message is 'B01', get friend PIDs.
3. Call sockProcFriendLogon.<br>
	3-1. Find PIDs from event message in the $scope.chatStorage.friendList.<br>
	3-2. If found, change that friend's status to online<br>
4. Show materialize toast. (Top screen message)


