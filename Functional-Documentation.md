# Describing the multipart request

### Constrain the type of multipart request

#### MultipartRequest Attribute
The MultipartRequest attributes `Type `parameter specifies what multipart content types are accepted by the action.  1 or more can be supplied.
```C#
[MultipartRequest(Type = MultipartRequestAttribute.MultiPartType.Mixed | MultipartRequestAttribute.MultiPartType.FormData | MultipartRequestAttribute.MultiPartType.Related)]
```
#### Swagger UI Behavior
The types chosen, via the MultiPartRequest attribute cause the swagger ui to present the corresponding mime type(s) for selection:  

![image](https://user-images.githubusercontent.com/28133437/193339631-4dcbfe48-d46c-418d-a422-7401abc545d1.png)

#### Swagger Http Request
The type attribute affects the `content-type` request header that will be used by the swagger UI when invoking the action:
```
POST https://localhost:44313/PostMultipartContentSample HTTP/1.1
Accept: application/xml
Content-Type: multipart/related;Boundary=myboundary
...
```


