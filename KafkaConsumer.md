
<a name="KafkaConsumer"></a>
## KafkaConsumer ⇐ <code>NetworkClient</code>
A Kafka client that consumes records from an [Apache Kafka](http://kafka.apache.org/documentation.html) cluster. 
Requires Kafka 0.9.0 or later. 
It is modeled after the [Kafka Java consumer](http://kafka.apache.org/090/javadoc/index.html?org/apache/kafka/clients/consumer/KafkaConsumer.html)

**Kind**: global class  
**Extends:** <code>NetworkClient</code>  

* [KafkaConsumer](#KafkaConsumer) ⇐ <code>NetworkClient</code>
  * [new KafkaConsumer(consumerConfig)](#new_KafkaConsumer_new)
  * [.assign(partitions)](#KafkaConsumer+assign)
  * [.poll(timeout)](#KafkaConsumer+poll)
  * [.subscribe(topics)](#KafkaConsumer+subscribe)

<a name="new_KafkaConsumer_new"></a>
### new KafkaConsumer(consumerConfig)
Create a new KafkaConsumer


| Param | Type | Description |
| --- | --- | --- |
| consumerConfig | <code>Object</code> | configuration properties for the Kafka client |
| consumerConfig.bootstrapBrokers | <code>Array.&lt;{host: string, port:number}&gt;</code> | list of Kafka brokers used to establish the initial connection to the Kafka cluster |
| consumerConfig.clientId | <code>string</code> | Identifier string to pass to the Kafka broker when making requests |
| consumerConfig.secureConnection | <code>boolean</code> | Indicates whether or not TLS connections are required to communicate with the Kafka cluster |
| consumerConfig.tlsOptions | <code>Object</code> | Options to pass to TLS connection @see [NodeJS TLS connect options](https://nodejs.org/docs/latest-v0.12.x/api/tls.html#tls_tls_connect_options_callback) |
| consumerConfig.saslRequired | <code>boolean</code> | Indicates whether or not SASL authentication is required to connect to the Kafka cluster |
| consumerConfig.saslOptions | <code>Object</code> |  |

<a name="KafkaConsumer+assign"></a>
### kafkaConsumer.assign(partitions)
Use this method if you do not wish to have Kafka manage partition assignments for this consumer.  
Manual topic assignment through this method does not use the consumer's group management functionality. 
As such, there will be no rebalance operation triggered when group membership or cluster and topic metadata change. 
Note that it is not possible to use both manual partition assignment with [assign](#KafkaConsumer+assign) 
and group assignment with [subscribe](#KafkaConsumer+subscribe)

**Kind**: instance method of <code>[KafkaConsumer](#KafkaConsumer)</code>  
**Summary**: Manually assign a list of partitions to this consumer  

| Param | Type | Description |
| --- | --- | --- |
| partitions | <code>Array.&lt;{topic: string, port:partition}&gt;</code> | The list of partitions to assign this consumer |

<a name="KafkaConsumer+poll"></a>
### kafkaConsumer.poll(timeout)
Fetch data for the topics or partitions specified using one of the subscribe/assign APIs. 
It is an error to not have subscribed to any topics or partitions before polling for data.

**Kind**: instance method of <code>[KafkaConsumer](#KafkaConsumer)</code>  

| Param | Type | Description |
| --- | --- | --- |
| timeout | <code>numnber</code> | The time, in milliseconds, spent waiting in poll if data is not available.  If 0, returns immediately with any records that are available now. Must not be negative. |

<a name="KafkaConsumer+subscribe"></a>
### kafkaConsumer.subscribe(topics)
Subscribe to the given list of topics to get dynamically assigned partitions. 
Topic subscriptions are not incremental. This list will replace the current assignment (if there is one). 
It is not possible to combine [topic subscription](#KafkaConsumer+subscribe) with group management 
with manual partition assignment through [assign](#KafkaConsumer+assign)

**Kind**: instance method of <code>[KafkaConsumer](#KafkaConsumer)</code>  

| Param | Type | Description |
| --- | --- | --- |
| topics | <code>Array.&lt;string&gt;</code> | The list of topics to subscribe to |

