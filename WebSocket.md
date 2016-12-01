System supports 3 main functionalities:
- establishing websocket connection with backend (to open websocket session)
- sending message:
 - calls rest service to send message
 - rest service sends response to all active web socket sessions and at the same time puts message into redis queue
 - listener on redis queue reads retrieved message and puts it into database
- get all messages:
 - calls rest service to retrieve all sent messages from mongo database and returns them to web page

Techologies used:
- Spring MVC
- SpringBoot
- WebSocket
- MongoDB
- Redis messaging/queues
- Thymeleaf

WebSocket with Spring Framework (Spring Boot, Spring MVC):
- http://docs.spring.io/spring/docs/current/spring-framework-reference/html/websocket.html
- https://spring.io/guides/gs/messaging-stomp-websocket/

Logging:
- http://docs.spring.io/spring-boot/docs/current/reference/html/howto-logging.html