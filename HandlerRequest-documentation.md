# Welcome to HandlerRequest documentation!

For all requests, you must send  **raw JSON**.
If the program crashed with the exception: “Database error,” it is an internal server error.

## **RequestLogin **

### **Requested data**

 1. URL: "(your url)/user/login"
 2. HTTP method: POST
 3. User login
 4. User password

### **Example**

> Data you send:
```
{
	"login" : "admin",
	"pass"  : "admin"
}
```
 > Data you receive  _**(if user exists)**_:
 
_Status code:_  _Ok – 200_
_Reply:_
```
{
	"login" : "admin",
	"id"  : "0"
}
``` 
 > Data you receive  _**(_if invalid login or password_)**_:

_Status code:_  _Unauthorized – 401_
_Reply:_
```
{
	"what": "Invalid login or password"
}
```

## **RequestSignUp**

### **Requested data**

 1. URL: "(your url)/user/sign_up"
 2. HTTP method: POST
 3. User login
 4. User password

### **Example**

> Data you send:
```
{
	"login" : "admin",
	"pass"  : "admin"
}
```

 > Data you receive  _**(if user exists)**_:
 
_Status code:_  _Bad request – 400_
_Reply:_
```
{
	"what": "User login \"admin\" already exist"
}
``` 
 > Data you receive  _**(_if user doesn't exist_)**_:

_Status code:_  _Ok – 200_
_Reply:_
```
{
	"Login": "admin",
	"id": 0
}
```

## **RequestSendMessages **

### **Requested data**

 1. URL: "(your url)user/send_message"
 2. HTTP method: PUT
 3. User message
 4. Sender
 5. Chat

### **Example**

> Data you send:
```
{
	"login"   : "admin",
	"sender"  : "0",
	"chat"    : "1"
}
```

 > Data you receive  _**(if chat exists)**_:
 
_Status code:_  _Ok – 200_
_Reply:_
```
	 ...
``` 

 > Data you receive  _**(if chat doesn't  exist)**_:
 
_Status code:_  _Bad Request – 400_
_Reply:_
```
{
	"what": "User with id: 0 is not participant of the chat with id: 1"
}
``` 

## **RequestGetMessage**

### **Requested data**

 1. URL: "(your url)/get_message"
 2. HTTP method: GET
 3. Chat title

### **Example**

> Data you send:
```
{
	"chat"   : "admin",
}
```

 > Data you receive  - ok:
 
_Status code:_  _Ok – 200_
_Reply:_
```
...
``` 


## **RequestGetChats**

### **Requested data**

 1. URL: "(your url)/get_chats"
 2. HTTP method: GET
 3. User login

### **Example**

> Data you send:
```
{
	"login"   : "admin",
}
```

 > Data you receive  - ok:
 
_Status code:_  _Ok – 200_
_Reply:_
```
	...
``` 