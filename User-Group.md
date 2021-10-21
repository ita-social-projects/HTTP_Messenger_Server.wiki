# User group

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