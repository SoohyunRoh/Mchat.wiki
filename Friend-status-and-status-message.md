If user changes their status or status message, their On-line friends have to know that immediately. Also, off-line friends have to see it when they log-in. So, the app should insert status and status message into the DB and sends it to their friends.<br>
The process is similar with login/logout.

[main.jsp](https://github.com/SoohyunRoh/mchat/blob/master/webapp/WEB-INF/views/main.jsp)

```html
<select name="userStatus" class="browser-default" ng-change="changeUserStatus()" ng-model="chatStorage.myStatus.status">
	<option ng-repeat="item in chatStorage.systemDefault.userStatusForUser" 
		value="{{item.code}}"
		ng-selected="{{chatStorage.myStatus.status == item.code}}">
		{{item.title}}
	</option>
</select>
```

[controller.js](https://github.com/SoohyunRoh/mchat/blob/master/webapp/WEB-INF/views/js/controller.js)

```javascript
$scope.changeUserStatus = function(){
	var data = {
		CODE:"A04",
		PID:$scope.chatStorage.myStatus.pid,
		STATUS:$scope.chatStorage.myStatus.status
	}
	socket.send(data);			//A04: Change user status
}
```
[SocketHandler.java](https://github.com/SoohyunRoh/mchat/blob/master/java/com/project/myapp/websocket/SocketHandler.java)

```java
} else if(code.equals("A04")){				//change user status
	pid = (String) jsonMain.get("PID");
	param1 = (String) jsonMain.get("STATUS");
	changeUserStatus(pid, param1);
}
...
public void changeUserStatus(String pid, String status) throws SQLException, JSONException {
	...
	int queryResult = this.socketService.updateUserStatus(query);
	...
	fPid = (String) iFriend.get("fpid");
	relation = (String) iFriend.get("relation");

	for(HashMap<?, ?> iFriend : friendList){
		if(pidSet.containsKey(fPid) && relation.equals("1"))
			...
			sendJSONMessageToSession(fPid, tempSend);
```

[controller.js](https://github.com/SoohyunRoh/mchat/blob/master/webapp/WEB-INF/views/js/controller.js)


```javascript
} else if(code == "B04") {	//Friend change status
	$scope.sockProcFriendStatusChange(data.PID, data.STATUS);
...
...
$scope.sockProcFriendStatusChange = function (fPid, status){
	var idx = $scope.chatStorage.friendList.findIndex(function(item){
		return item.pid == fPid;
	});
	if(idx > -1){
		$scope.chatStorage.friendList[idx].status = status;	
	}
}
```


Changing status and changing the status message is almost the same. So, I will explain one of them, status.<Br>
1. User changes their status
2. call Angular function in $scope, changeUserStatus()
3. send socket message to SocketHandler
4. SocketHandler receives a message and calls changeUserStatus.
5. Update user status in DB, and send user status to online friends.
6. When friends get that message, update their friend's status.

