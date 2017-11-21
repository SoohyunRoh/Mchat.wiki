If a user sends a message or receives a message from a friend, the user should be informed even if the user doesn't focus on the friend chat screen. <br>
<br>

1. New sign on the chat list screen<br>
<img src="https://github.com/SoohyunRoh/mchat/blob/master/screenshot/local-newChatList.jpg" width="400px" /><br>

2. If the user clicks a friend tag on the chat list, the user can start a chatting or ignore that.<Br>
<img src="https://github.com/SoohyunRoh/mchat/blob/master/screenshot/local-newChatListMenu.jpg" width="400px" /><br>

3. Also, the user can be informed by the red dot on the chat list tag.<br>
<img src="https://github.com/SoohyunRoh/mchat/blob/master/screenshot/local-sendChatAndRedDotOnFriend.jpg" width="400px" /><br>
<br>

To make this, I added a variable at DB and storage factory on the client and method<Br>
<br>

[controller.js](https://github.com/SoohyunRoh/mchat/blob/master/webapp/WEB-INF/views/js/controller.js)<Br>
check a new message<Br>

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

```javascript
$scope.sendMessage = function(fpid, block, chatId){
		if(block)return;	//Do nothing when send message to blocked user
		else {
			message = angular.element('#mc_fcMessage').val();
			if(message != ""){
				var data = {
					CODE:"A20",
					PID:$scope.chatStorage.myStatus.pid,
					FPID:fpid,
					CHATID:chatId,
					MESSAGE:message
					
				}
				angular.element('#mc_fcMessage').val('');
				socket.send(data);
				
				var idx = $scope.chatStorage.friendList.findIndex(function(item){
					return item.pid == fpid;
				});
				
				var newMessage = {
					sender: '1',
					datetime:new Date(),
					read:'Y',
					message:message
				}
				$scope.chatStorage.friendList[idx].message.push(newMessage);
				var chatObj = angular.element('.mc_friendChatBoard');
				chatObj.animate({scrollTop :  $(".mc_friendChatBoard")[0].scrollHeight}, 400);
			}
		}
	}
```




