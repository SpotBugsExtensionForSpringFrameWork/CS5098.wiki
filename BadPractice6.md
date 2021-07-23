Bug Pattern Name: NON_SPECIFIC_WRAPPED_EXCEPTION_THROW <br> 
Short Description: Use ResponseStatusException over @ResponseStatus.

## Description
In terms of exception handling history, before Spring 3.2, HandlerExceptionResolver and @ExceptionHandler annotation were used, since 3.2 @ControllerAdvice was introduced, in Spring 5 ResponseStatusException was introduced. It is obvious that newer features supplement old ones. Thus, it is better to use ResponseStatusException primarily.

<br>
ResponseStatusException usage has few benefits [baeldung](https://www.baeldung.com/spring-response-status-exception) :

- Firstly, exceptions of the same type can be processed separately and different status codes can be set on the response, reducing tight coupling
- Secondly, it avoids the creation of unnecessary additional exception classes
- Finally, it provides more control over exception handling, as the exceptions can be created programmatically

<br>
We can use the @ResponseStatus annotation to set the status and reason in our HTTP response, BUT it creates tight coupling - all exceptions of type ActorNotFoundException will generate the same error message and status code in the response.

```java
// Bad Case which always makes same error message (causing hard to debug)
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
// Example 1
@GetMapping("/actor/{id}")
public String getActorName(@PathVariable("id") int id) {
    try {
        return actorService.getActor(id);
    } catch (ActorNotFoundException ex) {
        throw new ResponseStatusException( // like this
          HttpStatus.NOT_FOUND, "Actor Not Found", ex); 
    }
}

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

----------------------------------------------------
// Example 2
@PutMapping("/actor/{id}/{name}")
public String updateActorName(
  @PathVariable("id") int id, 
  @PathVariable("name") String name) {
 
    try {
        return actorService.updateActor(id, name);
    } catch (ActorNotFoundException ex) {
        throw new ResponseStatusException(
          HttpStatus.BAD_REQUEST, "Provide correct Actor Id", ex);
    }
}

// Client-side result
$ curl -i -s -X PUT http://localhost:8081/actor/8/BradPitt
HTTP/1.1 400
...
{
    "timestamp": "2018-02-01T04:28:32.917+0000",
    "status": 400,
    "error": "Bad Request",
    "message": "Provide correct Actor Id",
    "path": "/actor/8/BradPitt"
}
```

## Reference List
- https://www.baeldung.com/spring-response-status-exception#responsestatus
- https://www.baeldung.com/exception-handling-for-rest-with-spring