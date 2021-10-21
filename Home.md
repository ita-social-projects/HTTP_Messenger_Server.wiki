Welcome to the HTTP_Messenger_Server wiki!

# Requests

* For all requests, you must send  **raw JSON**.  
* If the program crashed with the exception: “Database error,” it is an internal server error.  
* If JSON key is invalid server will send answer:

_Status code:_  _Bad Request – 400_
_Reply:_
```
INVALID JSON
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