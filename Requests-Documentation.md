
# Requests

For all requests, you must send  **raw JSON**.
If the program crashed with the exception: “Database error,” it is an internal server error.
If JSON key is invalid server will send answer.

_Status code:_  _Bad Request – 400_
_Reply:_
```
INVALID JSON
``` 

## **Login**

### **Requested data**

 1. URL: "(your url)/user/login"
 2. HTTP method: POST
 3. User login
 4. User password

### **Example**

> Data you send:
```
{
    "login" : "test",
    "pass" : "test"
}
```
 > Data you receive  _**(if user exists)**_:
 
_Status code:_  _Ok – 200_
_Reply:_
```
{
    "login": "test",
    "token": "test"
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

 ## **SignUp**

### **Requested data**

 1. URL: "(your url)/user/sign_up"
 2. HTTP method: POST
 3. User login
 4. User password

### **Example**

> Data you send:
```
{
    "login" : "test",
    "pass" : "test"
}
```


 > Data you receive  _**(_if user doesn't exist_)**_:

_Status code:_  _Ok – 200_
_Reply:_
```
{
    "status": "OK"
}
```

 > Data you receive  _**(if user exists)**_:
 
_Status code:_  _Bad Request – 400_
_Reply:_
```
{
    "what": "Such user login already exists"
}
``` 

 ## **ChangeLogin**

### **Requested data**

  1. URL: "(your url)/user/change_login"
 2. HTTP method: POST
 3. Access Token
 4. User login (to change)

### **Example**

> Data you send:
```
{
    "token" : "test",
    "login" : "test"
}
```
 > Data you receive  _**(if login doesn't exist)**_:
 
_Status code:_  _Ok – 200_
_Reply:_
```
{
    "status": "OK"
}
``` 

 > Data you receive  _**(if login exists)**_:
 
_Status code:_  _Bad Request – 400_
_Reply:_
```
{
    "what": "Such user login already exists"
}
``` 

 > Data you receive  _**(if invalid access token)**_:
 
_Status code:_  _Bad Request – 400_
_Reply:_
```
{
    "what": "Invalid access token"
}
``` 

## **ChangePassword**


### **Requested data**

1. URL: "(your url)/user/change_password"
2. HTTP method: POST
3. Current password
4. New password

### **Example**

  

> Data you send:

```
{
    "token" : "test",
    "pass" : "test",
    "new_pass" : "test1"
}
```

> Data you receive  _**(if everything is ok)**_:

_Status code:_  _Ok – 200_

_Reply:_

```
{
    "status": "OK"
}
```

> Data you receive  _**(if [current pass] == [new pass])**_:

_Status code:_  _Ok – 200_

_Reply:_

```
{
    "status": "OK"
}
```

> Data you receive  _**(if current pass is wrong)**_:

_Status code:_  _Bad Request – 400_

_Reply:_

```
{
    "what": "Invalid password"
}
```

> Data you receive  _**(if invalid access token)**_:

_Status code:_  _Bad Request – 400_

_Reply:_

```

{

"what": "Invalid access token"

}

```

## **Logout**

### **Requested data**

1. URL: "(your url)/user/logout"
2. HTTP method: POST
3. Acces token


### **Example**

  

> Data you send:

```
{
    "token" : "nc2526m1nkm708y9nk1fgq3xnk16v247"
}
```

> Data you receive  _**(if everything is ok)**_:

_Status code:_  _Ok – 200_

_Reply:_

```
{
    "status": "OK"
}
```

> Data you receive  _**(if invalid access token)**_:

_Status code:_  _Bad Request – 400_

_Reply:_

```

{

"what": "Invalid access token"

}

```

## **FindUsers**

  

### **Requested data**

1. URL: "(your url)/user/find_users"
2. HTTP method: POST
3. Acces token
4. User login which you are looking for

### **Example**

  

> Data you send:

```
{
    "token" : "nc2526m1nkm708y9nk1fgq3xnk16v247",
    "search_string" : "admin"
}
```

> Data you receive  _**(if there is login that you put)**_:

_Status code:_  _Accepted – 202_

_Reply:_

```
{
    "size": 1,
    "users": [
        {
            "login": "test"
        }
    ]
}
```

> Data you receive  _**(if there isn't login that you put)**_:

_Status code:_  _Accepted – 202_

_Reply:_

```
{
    "size": 0,
    "users": null
}
```
> Data you receive  _**(if invalid access token)**_:

_Status code:_  _Bad Request – 400_

_Reply:_
```
{

"what": "Invalid access token"

}
```

## **GetChats**

  

### **Requested data**

  

1. URL: "(your url)/user/get_chats"

2. HTTP method: POST
3. Acces Token

### **Example**

  

> Data you send:

```
{
    "token" : "test"
}
```

> Data you receive  _**(if user has chats)**_:

_Status code:_  _Accepted – 202_

_Reply:_

```
{
    "chats": [
        {
            "id": 0,
            "title": "test"
        }
    ],
    "size": 1
}
```

> Data you receive  _**(if user doesn't have any chats)**_:

_Status code:_  _Accepted – 202_

_Reply:_

```
{
    "chats": null,
    "size": 0
}
```


> Data you receive  _**(if invalid access token)**_:

_Status code:_  _Bad Request – 400_

_Reply:_

```
{

"what": "Invalid access token"

}
```


## **GetChatParticipants**

  

### **Requested data**

  

1. URL: "(your url)/chat/get_participants"
2. HTTP method: POST
3. Acces Token
4. Chat id

  

### **Example**

  

> Data you send:

```
{
    "token"   : "test",
    "chat_id" : 0
}
```

> Data you receive  _**(if everything is ok)**_:

_Status code:_  _Accepted – 202_

_Reply:_

```
{
    "size": 1,
    "users": [
        {
            "login": "test"
        }
    ]
}
```

> Data you receive  _**(if chat doesn't exist)**_:

_Status code:_  _Accepted – 202_

_Reply:_

```
{
    "size": 0,
    "users": null
}
```
> Data you receive  _**(if invalid access token)**_:

_Status code:_  _Bad Request – 400_

_Reply:_
```
{

"what": "Invalid access token"

}
```

## **CreateNewChat**

  

### **Requested data**

  

1. URL: "(your url)/chat/create_new"

2. HTTP method: POST
3. Acces token
4. Chat title
  

### **Example**

  

> Data you send:

```
{
    "token" : "test",
    "chat_title" : "test"
}
```

> Data you receive  _**(if everything is ok)**_:

_Status code:_  _Ok – 200_

_Reply:_

```
{
    "id": 0,
    "title": "test"
}
```

> Data you receive  _**(if invalid access token)**_:

_Status code:_  _Bad Request – 400_

_Reply:_

```
{

"what": "Invalid access token"

}
```


## **AddUser**

  

### **Requested data**

  

1. URL: "(your url)/chat/add_user"

2. HTTP method: POST
3. Access token
4. Chat id
5. User login you would like to add

  

### **Example**

  

> Data you send:

```
{
    "token" : "test",
    "chat_id" : 0,
    "login" : "test"
}
```

> Data you receive  _**(if everything is ok)**_:

_Status code:_  _Ok – 200_

_Reply:_

```
{
    "status": "OK"
} 
```

> Data you receive  _**(if user you want to add is already at the chat)**_:

_Status code:_  _401 - Unauthorized_

_Reply:_

```
{
    "what": "No such user"
}
```


> Data you receive  _**(if user, which want to add, isn't participant of the chat)**_:

_Status code:_  _401 - Unauthorized_

_Reply:_

```
{
    "what": "No such user"
}
```

> Data you receive  _**(if invalid access token)**_:

_Status code:_  _Bad Request – 400_

_Reply:_

```
{

"what": "Invalid access token"

}
```

## **LeaveChat**

  

### **Requested data**

  

1. URL: "(your url)/chat/leave"
2. HTTP method: POST
3. Access token
4. Chat id
5. User login which you want to delete from the chat

  

### **Example**

  

> Data you send:

```
{
    "token" : "test",
    "chat_id" : 0,
    "login" : "test"
}
```

> Data you receive  _**(if everything is ok)**_:

_Status code:_  _Ok – 200_

_Reply:_

```
{
    "status": "OK"
}
```

> Data you receive  _**(if user isn't at the chat, or chat doesn't exist)**_:

_Status code:_  _Ok – 401_

_Reply:_

```
{
    "what": "No such user"
}
```

  

> Data you receive  _**(if invalid access token)**_:

_Status code:_  _Bad Request – 400_

_Reply:_

```
{

"what": "Invalid access token"

}
```


## **SendMessage**

  

### **Requested data**

  

1. URL: "(your url)/messages/send"

2. HTTP method: POST
3. Access token
4. Message
5. Chat id

  

### **Example**

  

> Data you send:

```
{
    "token" : "test",
    "message" : "hello",
    "chat_id" : 0
    
}
```

> Data you receive  _**(if everything is ok)**_:

_Status code:_  _Ok – 200_

_Reply:_

```
{
    "content": "hello",
    "id": 0,
    "sender": "test",
    "timestamp": "2000-01-01 00:00:00.000"
}  
```

> Data you receive  _**(if user isn't at the chat)**_:

_Status code:_  _Bad Request – 400_

_Reply:_

```
{
    "what": "You are not participant of the chat"
} 
```

> Data you receive  _**(if invalid access token)**_:

_Status code:_  _Bad Request – 400_

_Reply:_

```
{

"what": "Invalid access token"

}
```

## **GetMessage**

  

### **Requested data**

  

1. URL: "(your url)/messages/get"

2. HTTP method: POST
3. Access token
4. Last message id
5. Chat id

  

### **Example**

  

> Data you send:

```
{
    "token" : "test",
    "last_message_id" : 0,
    "chat_id" : 0
}  
```

> Data you receive  _**(if everything is ok)**_:

_Status code:_  _Accepted – 202_

_Reply:_

```
{
    "messages": [
        {
            "content": "hello",
            "message_id": 4,
            "sender": "test",
            "timestamp": "2000-01-01 00:00:00.000"
        }
    ],
    "size": 1
}  
```

> Data you receive  _**(if user isn't participant of the chat or chat doesn't exist)**_:

_Status code:_  _Accepted – 202_

_Reply:_

```
{
    "messages": null,
    "size": 0
} 
```


> Data you receive  _**(if invalid access token)**_:

_Status code:_  _Bad Request – 400_

_Reply:_

```
{

"what": "Invalid access token"

}
```

# URL

```
// /user/...

void _requestLogin (const http_request& request);

void _requestSignUp  (const http_request& request);

void _requestChangeLogin (const http_request& request);

void _requestChangePassword  (const http_request& request);

void _requestLogout  (const http_request& request);

void _requestFindUsers (const http_request& request);

void _requestGetUserChats  (const http_request& request);

  

// /chat/....

void _requestGetChatParticipants (const http_request& request);

void _requestCreateNewChat (const http_request& request);

void _requestAddUserToChat (const http_request& request);

void _requestLeaveChat (const http_request& request);

  

// /messages/...

void _requestGetMessages (const http_request& request);

void _requestSendMessages  (const http_request& request);
```

1-> choose a group of requests (there are three, each group is marked // / user /…, etc.)
2-> select the request and then take the "request" and divide the request into words with the symbol "_"

Example of a request ChangePassword:

1-> is in the /user group
2-> (request) ChangePassword
separate the words /change_password
3-> / user / change_password

To avoid repeats. If at the request link is word from the group, we remove it

/ chat / get_chat_participants. |=> / chat / get_participants

Works with the plural in the same way, but with

/ user / find_user

Cannot be reduced to

/ user / find

We are looking for a user, and not something else, because it may appear in the future

/ user / find_chat



