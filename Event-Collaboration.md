# Use Case
Spam detection for comments would be a complex offline operation in a real world application, likely leveraging heavy weight techniques like machine learning and natural language processing. We wanted to simulate the system design one might use, while applying a simple spam detection algorithm.

# Design
The spam detection system is broken into three parts:
* Publisher - the publisher is the CreatePost http endpoint that delegates the heavy operation of spam detection to an offline operation.
* Message Queue - RabbitMQ hosts the message queue. We created a topic called 'spam'. https://moose.rmq.cloudamqp.com/#/queues/hsmwnpfw/spam
![image](https://user-images.githubusercontent.com/70919282/163502604-e9a372da-a706-4da4-ad9e-30d51a4ff2eb.png)
* Subscriber - the subscriber is a Worker in heroku (implemented in nodejs + javascript) that listens for messages. Every 15 messages, it kicks off a process that reads recent messages and deletes some messages if there are too many with the exact same text.

# Code
* The worker can be found here https://github.com/tgwalker93/CryptoGremlins/blob/main/worker.js
* The RabbitMQ publisher can be found here https://github.com/tgwalker93/CryptoGremlins/blob/main/messaging/messaging.js
* The publishing of the actual message is here https://github.com/tgwalker93/CryptoGremlins/blob/main/routes/api/comment.js#L72