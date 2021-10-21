# Chat group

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