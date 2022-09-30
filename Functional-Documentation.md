# Describing the multipart request

#### Constrain the type of multipart request
The MultipartRequest attributes `Type `parameter specifies what multipart content types are accepted by the action.  1 or more can be supplied.
```C#
[MultipartRequest(Type = MultipartRequestAttribute.MultiPartType.Mixed | MultipartRequestAttribute.MultiPartType.FormData | MultipartRequestAttribute.MultiPartType.Related)]
```

The type attribute affects the `content-type` request header:
```
POST https://localhost:44313/PostMultipartContentSample HTTP/1.1
Accept: application/xml
Content-Type: multipart/related;Boundary=myboundary
...
```


