Bug name:

## Description
We can use the @ResponseStatus annotation to set the status and reason in our HTTP response, BUT it creates tight coupling. All exceptions of type ActorNotFoundException will generate the same error message and status code in the response.
```java
@ResponseStatus(code = HttpStatus.NOT_FOUND, reason = "Actor Not Found")
public class ActorNotFoundException extends Exception {
    // ...
}
```

## Solutions
Use ResponseStatusException
```java
// 3 ways to generate
ResponseStatusException(HttpStatus status)
ResponseStatusException(HttpStatus status, java.lang.String reason)
ResponseStatusException(
  HttpStatus status, 
  java.lang.String reason, 
  java.lang.Throwable cause
)
```

Example
```java
@GetMapping("/actor/{id}")
public String getActorName(@PathVariable("id") int id) {
    try {
        return actorService.getActor(id);
    } catch (ActorNotFoundException ex) {
        throw new ResponseStatusException( // like this
          HttpStatus.NOT_FOUND, "Actor Not Found", ex); 
    }
}
----------------------------------------------------
// Client-side result
$ curl -i -s -X GET http://localhost:8081/actor/8
HTTP/1.1 404
Content-Type: application/json;charset=UTF-8
Transfer-Encoding: chunked
Date: Sat, 26 Dec 2020 19:38:09 GMT

{
    "timestamp": "2020-12-26T19:38:09.426+00:00",
    "status": 404,
    "error": "Not Found",
    "message": "",
    "path": "/actor/8"
}
```

## Reference List
https://www.baeldung.com/spring-response-status-exception#responsestatus
