Users can change their portrait image file.<br>
<Br>

## Portrait change modal
<img src="https://github.com/SoohyunRoh/mchat/blob/master/screenshot/local-portraitModal.jpg" width="400px" /><BR>

[main.jsp](https://github.com/SoohyunRoh/mchat/blob/master/webapp/WEB-INF/views/main.jsp)

```HTML
<script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/danialfarid-angular-file-upload/12.2.13/ng-file-upload.min.js"></script>
```

[controller.js](https://github.com/SoohyunRoh/mchat/blob/master/webapp/WEB-INF/views/js/controller.js)

```javascript
	$scope.fileUpload = function() {
		$scope.uploadPercent = "";
		Upload.upload({
            		url: 'upload',
           		data: {
            			file: $scope.file, 
            			pid: $scope.chatStorage.myStatus.pid
            		}
		}).progress(function(e) {    
			var progressPercentage = parseInt(100.0 * e.loaded / e.total);
	        	$scope.uploadPercent = progressPercentage + '%';
		}).success(function (data, status, headers, config) {
			$scope.uploadPercent = "DONE";
			$scope.chatStorage.myStatus.portraitFile = data.result;
			var data = {
				CODE:"A06",
				PID:$scope.chatStorage.myStatus.pid,
				FILE:data.result
			}
			socket.send(data);			//A04: Change user status
	    	});
	}
```

Load file data into Upload object and send it to the server.

[pom.xml](https://github.com/SoohyunRoh/mchat/blob/master/pom.xml)

```xml
<dependency>
	<groupId>commons-fileupload</groupId>
	<artifactId>commons-fileupload</artifactId>
	<version>1.3.1</version>
</dependency>  
```
<br>

[UploadController.java](https://github.com/SoohyunRoh/mchat/blob/master/java/com/project/myapp/controller/UploadController.java)

```java
	@RequestMapping(value={"upload"}, method={org.springframework.web.bind.annotation.RequestMethod.POST, RequestMethod.HEAD})
	public void upload(
			HttpSession session, 
			HttpServletResponse response, 
			@RequestParam("file") MultipartFile file, 
			@RequestParam("pid") String pid ) throws JSONException, IOException, FormatException {

		String uploadPath = session.getServletContext().getRealPath("/WEB-INF/views/").concat("images").concat(File.separator);  
		String originalName = file.getOriginalFilename();
		String exec = originalName.substring(originalName.lastIndexOf(".") + 1, originalName.length());
		String now = new SimpleDateFormat("yyyyMMddHmsS").format(new Date());
		String filename = pid.concat(now).concat(".").concat(exec);
		List<String> acceptExec = Arrays.asList("jpg", "jpeg", "png", "gif", "bmp");
		
		if(exec == null)throw new FormatException("Not found a File extension");
		if(exec.equals(""))throw new FormatException("Not found a File extension");
		if(!acceptExec.contains(exec.toLowerCase()))throw new FormatException("Found unacceptable file extension");
		if(file.getSize() > 10000000)throw new FormatException("Exceed maximum file size");
		
		CommonsMultipartFile cmf = (CommonsMultipartFile) file;
		HashMap query = new HashMap();
		query.put("pid", pid);
		query.put("utime", now);
		query.put("exe", exec);
		
		File uploadFile = new File(uploadPath);
		if (!uploadFile.exists()) {
			uploadFile.mkdirs();
	    	}
		
		File realFile = new File(uploadPath + filename);
		JSONObject ret = new JSONObject();
		
		try {
			cmf.transferTo(realFile);
			socketService.insertPortrait(query);
			ret.put("result", filename);
		} catch (IllegalStateException e) {
			logger.info(e.getMessage());
			ret.put("result", -1);
		} catch (IOException e) {
			logger.info(e.getMessage());
			ret.put("result", -1);
		} catch(SQLException e) {
			logger.info(e.getMessage());
			ret.put("result", -1);
		}

		response.setContentType("application/json");
	    	response.getWriter().print(ret); 
	}
```

UploadController has only one method that receives file object and PID.<BR>
It throws JSON, IO, and FormatException, which I created.<Br>

```java
cmf.transferTo(realFile);
socketService.insertPortrait(query);
```

This line sends the file to the server.<br>
And it inserts the filename(PID + CREATE TIME) and extension name to DB.<BR>
<Br>
If change portrait is successful, the client sends socket messages to the server. <br>
This process is almost same as change status.


