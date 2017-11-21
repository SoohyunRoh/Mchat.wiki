Block, delete, unblock and revoke function uses the same method in SocketHandler, but SQL query is different.<br>
<br>
User can block, unblock and remove their friend on this menu.<Br>
<img src="https://github.com/SoohyunRoh/mchat/blob/master/screenshot/local-friendOptions.jpg" width="400px" /><Br>
<br>
Left user block right user. Right user doesn't know left user's online status.<br>
And left user can't start chatting with the user who blocks by themselves.<br>
<img src="https://github.com/SoohyunRoh/mchat/blob/master/screenshot/local-blockFriend.jpg" width="800px" /><Br>
<br>
If user remove a friend, app shows this modal<br>
<img src="https://github.com/SoohyunRoh/mchat/blob/master/screenshot/local-removeFriend.jpg" width="400px" /><Br>
<br>
After that, user can find who deleted friends on this modal.<br>
This modal provides revoke a friend function.<br>
<img src="https://github.com/SoohyunRoh/mchat/blob/master/screenshot/local-showDeletedFriend.jpg" width="400px" /><br>

If user revokes a deleted friend, that friend will appear on friend list, but they are still blocked status.<br>
<br>

[socketSupport.xml](https://github.com/SoohyunRoh/mchat/blob/master/resources/mapper/socketSupport.xml)

```XML
<update id="updateFriendRelation" parameterType="HashMap">
	UPDATE	FRIEND F SET
		F.RELATION = #{relation}
	WHERE	F.PID = #{pid}
	AND		F.FPID = #{fpid}
</update>
```

SocketHandler calls this SQL query whatever the previous relationship.<br>
relations 1: Normal, 2: Block, 9: Delete.<br>
So. Changing relation to 2 is block or revoke. 1 is UnBlock. And changing to 9 is deleted.<br>
<br>
Exceptionally, revoke process needs to get friend information because the user doesn't have deleted user's information.<BR>

```XML
<select id="getSingleFriendInfo" parameterType="HashMap" resultMap="resultSingleFriendInfo">
	SELECT	U.PID,
		U.NAME,
		U.FDIGIT,
		U.STATUS,
		U.STATUS_MESSAGE,
		F.RELATION,
		CASE WHEN TO_DAYS(NOW()) - TO_DAYS(F.REG_DATE) <![CDATA[<=]]> 7 THEN 'Y' ELSE 'N' END NEWFRIEND,
		F.CHAT_ID,
		(	SELECT	CONCAT(IP.PID, IP.UTIME, '.', IP.EXE)
			FROM	PORTRAIT IP
			WHERE	IP.PID = U.PID
			AND		IP.SEQ = (	SELECT	MAX(IIP.SEQ) 
							FROM	PORTRAIT IIP 
							WHERE	IIP.PID = IP.PID
					 )
		) PORTRAIT_FILE
	FROM	FRIEND F JOIN USER U ON F.FPID = U.PID
	WHERE	F.PID = #{pid}
	AND		F.FPID = #{fpid}
</select>
```

This query is what 'C02' WebSocket code needs.