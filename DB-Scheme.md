## DB Scheme

### USER
<TABLE>
	<TR>
		<TD>COLUMN</TD>
		<TD>DATA TYPE</TD>
		<TD>NULL</TD>
		<TD>DEFAULT</TD>
		<TD>CONSTRAINT</TD>
		<TD>COMMENT</TD>
	</TR>
	<Tr>
		<TD>PID</TD>
		<TD>int(8)</TD>
		<TD>not null</TD>
		<TD>Auto_increment</TD>
		<TD>PK</TD>
		<TD>User key</TD>
	</Tr>
	<TR>
		<TD>EMAIL</TD>
		<TD>varchar(50)</TD>
		<TD>not null</TD>
		<TD></TD>
		<TD>Unique</TD>
		<TD>Email address</TD>
	</TR>
	<TR>
		<TD>FDIGIT</TD>
		<TD>char(4)</TD>
		<TD>not null</TD>
		<TD></TD>
		<TD></TD>
		<TD>Additional identifier</TD>
	</TR>
	<TR>
		<TD>NAME</TD>
		<TD>varchar(25)</TD>
		<TD>not null</TD>
		<TD></TD>
		<TD></TD>
		<TD>User name or nickname</TD>
	</TR>
	<TR>
		<TD>STATUS</TD>
		<TD>char(1)</TD>
		<TD>not null</TD>
		<TD>1</TD>
		<TD>in('1','2','3')</TD>
		<TD>User status:1-Normal, 2-Away, 3-Busy</TD>
	</TR>
	<TR>
		<TD>STATUS_MESSAGE</TD>
		<TD>varchar(50)</TD>
		<TD></TD>
		<TD></TD>
		<TD></TD>
		<TD>User status message</TD>
	</TR>
	<TR>
		<TD>STATUS_PRESET</TD>
		<TD>char(1)</TD>
		<TD>not null</TD>
		<TD>1</TD>
		<TD>in ('1','2','3','4')</TD>
		<TD>Default status value at login (4:logoff)</TD>
	</TR>
	<TR>
		<TD>PASSWORD</TD>
		<TD>char(40)</TD>
		<TD>not null</TD>
		<TD></TD>
		<TD></TD>
		<TD>password (Encrypted as AES)</TD>
	</TR>
	<TR>
		<TD>LAST_LOGIN_DATE</TD>
		<TD>timestamp</TD>
		<TD>not null</TD>
		<TD>now()</TD>
		<TD></TD>
		<TD>Last login date and time</TD>
	</TR>
	<TR>
		<TD>EMAIL_VERIFIED</TD>
		<TD>char(1)</TD>
		<TD>not null</TD>
		<TD>2</TD>
		<TD>in ('1','2')</TD>
		<TD>Email verified or not</TD>
	</TR>
	<TR>
		<TD>REG_DATE</TD>
		<TD>timestamp</TD>
		<TD>not null</TD>
		<TD>now()</TD>
		<TD></TD>
		<TD>Sign up date</TD>
	</TR>
</TABLE>

### VERIFY
<TABLE>
	<TR>
		<TD>COLUMN</TD>
		<TD>DATA TYPE</TD>
		<TD>NULL</TD>
		<TD>DEFAULT</TD>
		<TD>CONSTRAINT</TD>
		<TD>COMMENT</TD>
	</TR>
	<TR>
		<TD>SEND_SEQ</TD>
		<TD>int</TD>
		<TD>not null</TD>
		<TD>Auto_increment</TD>
		<TD>PK</TD>
		<TD>Sequence number</TD>
	</TR>
	<TR>
		<TD>PID</TD>
		<TD>int(8)</TD>
		<TD>not null</TD>
		<TD></TD>
		<TD>FK(USER.PID)</TD>
		<TD>User key</TD>
	</TR>
	<TR>
		<TD>CODE</TD>
		<TD>char(4)</TD>
		<TD>not null</TD>
		<TD></TD>
		<TD></TD>
		<TD>verify key value</TD>
	</TR>
	<TR>
		<TD>SEND_TIME</TD>
		<TD>timestamp</TD>
		<TD>not null</TD>
		<TD>now()</TD>
		<TD></TD>
		<TD>verify mail send date and time</TD>
	</TR>
</TABLE>

### FRIEND
<TABLE>
	<TR>
		<TD>COLUMN</TD>
		<TD>DATA TYPE</TD>
		<TD>NULL</TD>
		<TD>DEFAULT</TD>
		<TD>CONSTRAINT</TD>
		<TD>COMMENT</TD>
	</TR>
	<TR>
		<TD>FRIEND_SEQ</TD>
		<TD>int</TD>
		<TD>not null</TD>
		<TD>Auto_increment</TD>
		<TD>PK</TD>
		<TD>Sequence number</TD>
	</TR>
	<TR>
		<TD>PID</TD>
		<TD>int(8)</TD>
		<TD>not null</TD>
		<TD></TD>
		<TD>FK(USER.PID)</TD>
		<TD>user id(MAIN)</TD>
	</TR>
	<TR>
		<TD>FPID</TD>
		<TD>int(8)</TD>
		<TD>not null</TD>
		<TD></TD>
		<TD>FK(USER.PID)</TD>
		<TD>user id(FRIEND)</TD>
	</TR>
	<TR>
		<TD>RELATION</TD>
		<TD>char(1)</TD>
		<TD>not null</TD>
		<TD></TD>
		<TD>in ('1','2','9')</TD>
		<TD>Relation code:1-Friend, 2-Block, 9-Delete</TD>
	</TR>
	<TR>
		<TD>CHAT_ID</TD>
		<TD>int(9)</TD>
		<TD></TD>
		<TD></TD>
		<TD></TD>
		<TD>chatting data identifier</TD>
	</TR>
	<TR>
		<TD>REG_DATE</TD>
		<TD>timestamp</TD>
		<TD>not null</TD>
		<TD>now()</TD>
		<TD></TD>
		<TD>Registered date</TD>
	</TR>
</TABLE>

### FRIEND_REQ
<TABLE>
	<TR>
		<TD>COLUMN</TD>
		<TD>DATA TYPE</TD>
		<TD>NULL</TD>
		<TD>DEFAULT</TD>
		<TD>CONSTRAINT</TD>
		<TD>COMMENT</TD>
	</TR>
	<TR>
		<TD>FRIEND_REQ_SEQ</TD>
		<TD>int</TD>
		<TD>not null</TD>
		<TD>Auto_increment</TD>
		<TD>PK</TD>
		<TD>Sequence number</TD>
	</TR>
	<TR>
		<TD>PID</TD>
		<TD>int(8)</TD>
		<TD>not null</TD>
		<TD></TD>
		<TD>FK(USER.PID)</TD>
		<TD>User id whom sent request</TD>
	</TR>
	<TR>
		<TD>REQUEST_PID</TD>
		<TD>int(8)</TD>
		<TD>not null</TD>
		<TD></TD>
		<TD>FK(USER.PID)</TD>
		<TD>User id whom received request</TD>
	</TR>
	<TR>
		<TD>STATUS</TD>
		<TD>char(1)</TD>
		<TD>not null</TD>
		<TD></TD>
		<TD>in('1','2','3','9')</TD>
		<TD>Request status:1-Requested, 2-Accepted, 3-Declined, 9-Request cancel</TD>
	</TR>
	<TR>
		<TD>REG_DATE</TD>
		<TD>timestamp</TD>
		<TD>not null</TD>
		<TD>now()</TD>
		<TD></TD>
		<TD>Registered date</TD>
	</TR>
</TABLE>

### PORTRAIT
<TABLE>
	<TR>
		<TD>COLUMN</TD>
		<TD>DATA TYPE</TD>
		<TD>NULL</TD>
		<TD>DEFAULT</TD>
		<TD>CONSTRAINT</TD>
		<TD>COMMENT</TD>
	</TR>
	<TR>
		<TD>SEQ</TD>
		<TD>int(10)</TD>
		<TD>Auto_increment</TD>
		<TD></TD>
		<TD>PK</TD>
		<TD>Sequence number</TD>
	</TR>
	<TR>
		<TD>PID</TD>
		<TD>int(8)</TD>
		<TD>not null</TD>
		<TD></TD>
		<TD>FK(USER.PID)</TD>
		<TD>Upload user key</TD>
	</TR>
	<TR>
		<TD>UTIME</TD>
		<TD>char(18)</TD>
		<TD>not null</TD>
		<TD></TD>
		<TD></TD>
		<TD>Upload time</TD>
	</TR>
	<TR>
		<TD>EXE</TD>
		<TD>char(4)</TD>
		<TD>not null</TD>
		<TD></TD>
		<TD></TD>
		<TD>Portrait file extension</TD>
	</TR>
</TABLE>

### CHAT_HISTORY
<TABLE>
	<TR>
		<TD>COLUMN</TD>
		<TD>DATA TYPE</TD>
		<TD>NULL</TD>
		<TD>DEFAULT</TD>
		<TD>CONSTRAINT</TD>
		<TD>COMMENT</TD>
	</TR>
	<TR>
		<TD>CHAT_SEQ</TD>
		<TD>int</TD>
		<TD>not null</TD>
		<TD>Auto_increment</TD>
		<TD>PK</TD>
		<TD>Sequence number</TD>
	</TR>
	<TR>
		<TD>CHAT_ID</TD>
		<TD>int(9)</TD>
		<TD>not null</TD>
		<TD></TD>
		<TD></TD>
		<TD>Chatting data identifier</TD>
	</TR>
	<TR>
		<TD>SENDER_PID</TD>
		<TD>int(8)</TD>
		<TD>not null</TD>
		<TD></TD>
		<TD>FK(USER.PID)</TD>
		<TD>Message send user key</TD>
	</TR>
</TABLE>