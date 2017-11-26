## Receive a new message - 'New' icon

When a user sends a message to the online friend, the friend should be informed even if he isn't focused on chatting tab.<br>
I made several scenarios.<br>
First condition: It depends on which tab activated.<Br>
Second condition: Who sent the message.<Br>
So, I compounded these condition to show a 'new' icon or 'red dot'.<Br>
<br>
* 'New' on the chat list tab.<br>
<img src="https://github.com/SoohyunRoh/mchat/blob/master/screenshot/local-newChatList.jpg" width="400px"><Br>
* When click a list element.<br>
<img src="https://github.com/SoohyunRoh/mchat/blob/master/screenshot/local-newChatListMenu.jpg" width="400px"><Br>
* 'Red dot' on the chat list tab.(Left user sent a message to the right user.)<br>
<img src="https://github.com/SoohyunRoh/mchat/blob/master/screenshot/local-sendChatAndRedDotOnFriend.jpg" width="400px"><br>
<br>
And below code shows the variable that I made for handling new messages.<Br>

[controller.js](https://github.com/SoohyunRoh/mchat/blob/master/webapp/WEB-INF/views/js/controller.js)<br>

```javascript
$scope.sockProcGetChatMessage = function(data){
		var fPid = data.FPID;
		var message = data.MESSAGE;
		var chatSeq = data.CHATSEQ;	//FOR A CHECKING NEW MESSAGE OR NOT
		var read = 'N';
		if($scope.chatStorage.showPID == fPid && $scope.chatStorage.viewTab == 3){
			read = 'Y';				//FOR A CHECKING NEW MESSAGE OR NOT
		}
		
		var newMessage = {
			sender: '2',
			datetime:new Date(),
			read:read,
			message:message
		}
		
		var idx = $scope.chatStorage.friendList.findIndex(function(item){
			return item.pid == fPid;
		});
		$scope.chatStorage.friendList[idx].message.push(newMessage);
		
		if($scope.chatStorage.showPID == fPid){
			var chatObj = angular.element('.mc_friendChatBoard');
			$timeout(function(){}, 100);
			chatObj.animate({scrollTop :  $(".mc_friendChatBoard")[0].scrollHeight}, 400);
			if($scope.chatStorage.viewTab != 3){
				$scope.chatStorage.tab3New = true;
			} else {
				$scope.chatStorage.tab3New = false;
			}
		} else {
			if($scope.chatStorage.viewTab != 2){
				$scope.chatStorage.tab2New = true;
			}
		}
	}
```

----------------------------

This is the code for adding new messages to the chatting board.

```javascript
$scope.chatStorage.friendList[idx].message.push(newMessage);
```
----------------------------

* viewTab: Which tab was activated?
* showPID: Which friend was chatting with the user?

```javascript
if($scope.chatStorage.showPID == fPid && $scope.chatStorage.viewTab == 3){
	read = 'Y';				//FOR A CHECKING NEW MESSAGE OR NOT
}
```

----------------------------

Filter

```javascript
	$scope.hasNewMessage = function(pid){
		var ret = false;
		var idx = $scope.chatStorage.friendList.findIndex(function(item){
			return item.pid == pid;
		});

		if(idx > -1){
			var tempMessage = $scope.chatStorage.friendList[idx].message;
			if(tempMessage[tempMessage.length - 1].read == 'N')ret = true;
		}
		return ret;
	}
```

[main.jsp](https://github.com/SoohyunRoh/mchat/blob/master/webapp/WEB-INF/views/main.jsp)

```html
<div class="col s1 mc_noticeIcon mc_s1" ng-if="hasNewMessage(personalMessages.pid) == true">New&nbsp</div>
```

----------------------------

## Send a message

Sending and receiving a message utilizes the WebSocket. And this process is similar to other process using WebSocket.
1. Send a message through the WebSocket. (user->server)
2. Insert the message into the CHAT_HISTORY table.
3. Send a message through the WebSocket. (server->friend)

<img src="https://github.com/SoohyunRoh/mchat/blob/master/screenshot/local-chating.jpg" width="400px"><Br>
<br>

I want to focus on the CHAT_HISTORY table because WebSocket transferring was referred to in other articles repeatedly.

[socketSupport.xml](https://github.com/SoohyunRoh/mchat/blob/master/resources/mapper/socketSupport.xml)
```XML
	<insert id="insertChatMessage" parameterType="HashMap">
		INSERT INTO	CHAT_HISTORY VALUES (
			null,
			#{chatId},
			#{pid},
			#{message},
			'Y',
			now()
		)
		<selectKey resultType="java.lang.String" keyProperty="chatSeq" order="AFTER">
			SELECT LAST_INSERT_ID()
		</selectKey>
	</insert>
```

In this SQL query, 'chatId' is shared with a friend. If a user has three friends, the user has three 'chatId'.<br>
It's the unique key of chatting room.<br>
So, this query inserts a message with 'chatId' and 'pid'.<br>
When user 101 and user 102 makes chatting room 900, and 101 said 'hi' to 102, this query makes<br>
"Insert into CHAT_HISTORY VALUES (null, 900, 101, 'hi', 'Y', now())."<br>
Which mean is "Sender is 101. 101 sent 'hi' to room '900' now."<br>
<br>
Last XML object 'selectKey' gets the last chatSeq from CHAT_HISTORY.<br>
It is necessary for marking 'READ'.<Br>
Finally, retrieve the 'chatSeq' property in HashMap from the query that was passed and return the value to SocketServiceImplement.<br>

[SocketServiceImplement.java](https://github.com/SoohyunRoh/mchat/blob/master/java/com/project/myapp/serviceImplement/SocketServiceImplement.java)

```java
	public String insertChatMessage(HashMap param) throws SQLException{
		String result = "";
		this.query.insert("socketSupport.insertChatMessage", param);
		result = (String) param.get("chatSeq");
		return result;
	}
```
