1. kafka消息存储在topic中

2. 每个topic可以分多个partiction

3. 如果将消息发送给每一个消费者，则每个消费者使用不同的group。
   如果将消息只发给消费者中的一个，则这些消费者使用相同的group。

4. 消息在单个partition上是有序的。如果要保持全局消息有序。则topic下只能有一个partition。

5. 如果一个group中partition数量多于消费者数量，则有的消费者会消费多个partition。
   如果一个group中partition数量少于消费者数量，则有的消费者会收不到数据。