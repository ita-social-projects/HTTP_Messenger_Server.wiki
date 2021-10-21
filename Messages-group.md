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