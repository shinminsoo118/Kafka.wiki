<h2> Kafka의 기본구성 요소와동작</h2>

- kafka는 발행-구독(publish-subscribe) 모델을 기반으로 동작하며 크게 producer, consumer, broker로 구성된다.

![](https://t1.daumcdn.net/cfile/tistory/253BF244550914E21A)

- kafka의 broker는 topic을 기준으로 메세지를 관리한다. Producer는 특정 topic의 메세지를 생성한 뒤 해당 메세지를 broker에 전달한다. broker가 전달받은 메세지를 topic별로 분류하여 쌓아놓으면, 해당 topic을 구독하는 consumer들이 메세지를 가져가서 처리하게 된다.
 
- kafka는 확장성(scale-out)과 고가용성을 위하여 broker들이 클러스터로 구성되어 동작하도록 설계되어 있다. 심지어 broker가 1개 밖에 없을때에도 클러스터로써 동작한다. 클러스터내의 broker에 대한 분산 처리는 아래의 그림과 같이 Apache Zookeeper가 담당한다.

![](https://t1.daumcdn.net/cfile/tistory/270D49435509151E2A)


<h2> 기존 메시징 시스템과의 차이점</h2>
(기존 메시징 시스템 : ActiveMQ, RabbitMQ 등)

- 대용량의 실시간 로그 처리에 특화되어 설계된 메시징 시스템으로써 기존 범용 메시징 시스템대비 TPS가 매우 우수하다. 단, 특화된 시스템이기 때문에 범용 메시징 시스템에서 제공하는 다양한 기능들은 제공하지 않는다.
- 분산 시스템을 기본으로 설계되었기 때문에,기존 메시징 시스템에 비해 분산 및 복제 구성을 손쉽게 할 수 있다.
- AMQP 프로토콜이나 JMS API를 사용하지 않고 단순한 메세지를 헤더를 지닌 TCP기반의 프로토콜을에 의한 오버헤드를 감소한다.
- Producer가 broker에게 다수의 메시지를 전송할 때 각 메시지를 개별적으로 전송해야하는 기존 메시징 시스템과는 달리, 다수의 메시지를 batch형태로 broker에게 한 번에 전달 할 수 있어 TCP/IP 라운드트립 횟수를 줄일 수 있다.
- 메시지를 기본적으로 메모리에 저장하는 기존 메시징 시스템과는 달리 메시지를 파일 시스템에 저장한다. <br />
1)