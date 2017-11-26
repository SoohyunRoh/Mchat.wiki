For add a friend, a user first needs to search for the friend. So, This app provides a search function.

## Friend Search Modal

<img src="https://github.com/SoohyunRoh/mchat/blob/master/screenshot/local-searchResult.jpg" width="400px" /><BR>
User can input a keyword for name, identifier 4 digit number or email address.<br>
And, they can find results including people who already have received their add friend request, and can cancel that request.<br>
In this screen shot, (x) icon shows that function.

## Paging
For displaying results of a search, DB result is divided by a number of rows per page.

[search.xml](https://github.com/SoohyunRoh/mchat/blob/master/resources/mapper/search.xml)

```xml
<select id="getSearchResult" parameterType="HashMap" resultMap="resultgetSearchResult">
	SELECT 	IR.PID,
		IR.FDIGIT,
		IR.NAME,
		CASE 	WHEN IR.STATUS = '9' THEN '0' 
			WHEN IR.STATUS = '3' THEN '1'
			ELSE IR.STATUS 
		END STATUS 
        FROM	(
			SELECT  U.PID,
				U.EMAIL,
				U.FDIGIT,
				U.NAME,
				IFNULL(F.STATUS,0) STATUS
			FROM	USER U LEFT JOIN 
				(	SELECT	*
					FROM 	FRIEND_REQ
					WHERE 	PID = #{pid}
				) F
				ON U.PID = F.REQUEST_PID
			<trim prefix="WHERE" prefixOverrides="OR">
				<if test='email eq "1"'>	<!-- email address -->
					LOWER(U.EMAIL) LIKE LOWER(CONCAT('%',#{keyword},'%'))
				</if>
				<if test='name.equals("1") and !fdigit.equals("1")'>		<!-- name -->
					OR	LOWER(U.NAME) LIKE LOWER(CONCAT('%',#{keyword},'%'))
				</if>
				<if test='fdigit eq "1"'>		<!-- name#fdigit -->
					OR	CONCAT(LOWER(U.NAME),'#',U.FDIGIT) LIKE CONCAT('%',#{keyword},'%')
				</if>
			</trim>
        	) IR 
        WHERE	IR.STATUS != 2
        ORDER BY IR.NAME, IR.FDIGIT
        LIMIT	#{start}, 5    <!-- Number of rows per page -->
	</select>
```

This query gets search conditions and a start page number.<Br>
Start page number is calculated at SeachController.<br>

[SearchController.java](https://github.com/SoohyunRoh/mchat/blob/master/java/com/project/myapp/controller/SearchController.java)

```java

	int iStartPageNumber = Integer.parseInt(startPagenumber);
	int startRowNumber = (Integer.parseInt(targetnumber) - 1) * 5;
	    
	HashMap query = new HashMap();
	query.put("pid", pid);
	query.put("keyword", keyword );

	// Keyword classification
	// test@aaa.bbb -> email:Y, name:N, fdigit:N	: Finding in email only
	// soohyun		-> email:N, name:Y, fdigit:N	: Finding in name only
	// soohyun#1234	-> email:N, name:Y, fdigit:Y	: Finding in name+'#'+fdigit 
	query.put("email",  keyword.indexOf('@') == -1 ? "0" : "1" );	//It's email string or not
	query.put("name", keyword.indexOf('@') == -1 ? "1" : "0");	//It's name string or not
	query.put("fdigit", keyword.indexOf('#') == -1 ? "0" : "1");	//It's digit or not
	query.put("start", startRowNumber);
	    
	String totalRow = searchService.getSearchResultCount(query);
	ArrayList searchResult = searchService.getSearchResult(query);
	    
	int iTotalRow = Integer.parseInt(totalRow);
	JSONArray pages = new JSONArray();
	JSONObject number = null;
	JSONObject result = new JSONObject();
	for(int i = iStartPageNumber - 1; i < iStartPageNumber +4; i++){
		if(i * 5 < iTotalRow){
			number = new JSONObject();
			number.put("number", i + 1);
			pages.put(number);
		}
	}
	    
	result.put("pageNumbers", pages);
	result.put("pagesOfResult", Math.ceil(iTotalRow / 5.0));
	result.put("viewPage", targetnumber);
	result.put("searchResult", searchResult);
```

As you can see, 'targetnumber' at second line came from request parameter.<Br>

[controller.js](https://github.com/SoohyunRoh/mchat/blob/master/webapp/WEB-INF/views/js/controller.js)

```javascript

$scope.movePage = function(reqType, targetNumber){
	var pageStartNumber = 0;
	if(reqType == 'prev'){
		pageStartNumber = targetNumber - ((targetNumber - 1) % 5) - 5;
		targetNumber = pageStartNumber;
	}else if(reqType == 'next'){
		pageStartNumber = targetNumber - ((targetNumber - 1) % 5) + 5;
		targetNumber = pageStartNumber;
	}else if(reqType == 'move'){
		pageStartNumber = targetNumber - ((targetNumber - 1) % 5);
	}

	if(pageStartNumber > 0){
		$scope.searchFriend(pageStartNumber, targetNumber);
	}
}

$scope.searchFriend = function(pageStartNumber, targetNumber){
		var sObc = angular.element('#searchKeyword');
		
		if(sObc.val().length < 3){
			alert("Must input at least 3 character");
		} else {
			$http({
				method: 'POST',
				url: 'searchFriend',
				data: {
					pid: $scope.chatStorage.myStatus.pid,
					keyword: sObc.val(),
					pageNumber: pageStartNumber,
					targetNumber: targetNumber
				}
			}).then(
				function(response){
					$scope.chatStorage.pageNumbers = response.data.pageNumbers;
					$scope.chatStorage.pagesOfResult = response.data.pagesOfResult;
					$scope.chatStorage.viewPage = response.data.viewPage;
					$scope.chatStorage.searchResult = response.data.searchResult;
					
					var obj = angular.element('#searchNoResult');
					if(response.data.pagesOfResult == "0"){
						obj.html('No result');
					} else {
						obj.html('');
					}
				},
				function(response){
					alert("fail:"+response);
				}
			);
		}
	}
```

1. Calculating targetNumber at $scope.move function.
2. Send request with targetNumber and keyword to SearchController.
3. SearchController analyses the request and assembles query.
4. Query returns a set of rows.

## Send friend request

If the user sends a friend request to another user on search results page, the other user can see the below screen.

<img src="https://github.com/SoohyunRoh/mchat/blob/master/screenshot/local-addFriendRequest.jpg" width="400px" /><BR>

If this user clicks 'v' button, two users can see each other on the friend list. <br>
If the user clicks 'x' button, the user who sent this request doesn't know that the request is rejected. <br>
Receiving, Sending a friend request, getting user information and accept or decline processes are similar to other processes. Send WebSocket request, insert or update DB, and send to another user.
