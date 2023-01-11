

* `WEB-SOCKET` client connects to `API-GATEWAY`
* `API-GATEWAY` performs simple validation on any received message from client. client receives error quickly if there is any.
* `API-GATEWAY` puts the received valid and augmented message from client into Redis stream based on type of message (`trade` or `payment` stream)
* Trade service pick that message and after parsing it, generate a new message for payment system on payment stream and also save that message in Redis to match it later after response comes back from payment
* Payment response to trade on `payment` stream
* Trade response to `API-GATEWAY` by using Redis stream
* All services (API-GATEWAY, TRADE, PAYMENT) use stream group to consume messages and ack it after pick it from stream.