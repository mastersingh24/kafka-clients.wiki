The Kafka producer<a name="KafkaProducer"></a>
## KafkaProducer ⇐ <code>NetworkClient</code>
A Kafka client that publishes to an [Apache Kafka](http://kafka.apache.org/documentation.html) cluster.
Requires Kafka 0.9.0 or later.

**Kind**: global class  
**Extends:** <code>NetworkClient</code>  

* [KafkaProducer](#KafkaProducer) ⇐ <code>NetworkClient</code>
  * [new KafkaProducer(producerConfig)](#new_KafkaProducer_new)
  * [.send(producerRecord, function(error,)](#KafkaProducer+send)

<a name="new_KafkaProducer_new"></a>
### new KafkaProducer(producerConfig)
Create a new KafkaProducer


| Param | Type | Description |
| --- | --- | --- |
| producerConfig | <code>Object</code> | configuration properties for the Kafka client |
| producerConfig.bootstrapBrokers | <code>Array.&lt;{host: string, port:number}&gt;</code> | list of Kafka brokers used to establish the initial connection to the Kafka cluster |
| producerConfig.clientId | <code>string</code> | Identifier string to pass to the Kafka broker when making requests |
| producerConfig.secureConnection | <code>boolean</code> | Indicates whether or not TLS connections are required to communicate with the Kafka cluster |
| producerConfig.tlsOptions | <code>Object</code> | Options to pass to TLS connection @see [NodeJS TLS connect options](https://nodejs.org/docs/latest-v0.12.x/api/tls.html#tls_tls_connect_options_callback) |
| producerConfig.saslRequired | <code>boolean</code> | Indicates whether or not SASL authentication is required to connect to the Kafka cluster |
| producerConfig.saslOptions | <code>Object</code> |  |

<a name="KafkaProducer+send"></a>
### kafkaProducer.send(producerRecord, function(error,)
Publish a message to the specified topic and partition

**Kind**: instance method of <code>[KafkaProducer](#KafkaProducer)</code>  
**Todo**

- [ ] Implement optional round-robin scheme for choosing partition if not provided in the producerRecord
- [ ] Implement support for choosing partition based on key


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| producerRecord | <code>Object</code> |  |  |
| producerRecord.topic | <code>string</code> |  | The topic this record is being sent to |
| [producerRecord.partition] | <code>number</code> | <code>0</code> | The partition to which the record will be sent |
| [producerRecord.key] | <code>Object</code> | <code></code> | Optional key used to determine the partition to which the record will be sent |
| producerRecord.value | <code>string</code> &#124; <code>Buffer</code> |  | The payload data |
| function(error, |  |  | message) callback |

<a name="KafkaProducer"></a>
## KafkaProducer ⇐ <code>NetworkClient</code>
A Kafka client that publishes to an [Apache Kafka](http://kafka.apache.org/documentation.html) cluster.
Requires Kafka 0.9.0 or later.

**Kind**: global class  
**Extends:** <code>NetworkClient</code>  

* [KafkaProducer](#KafkaProducer) ⇐ <code>NetworkClient</code>
  * [new KafkaProducer(producerConfig)](#new_KafkaProducer_new)
  * [.send(producerRecord, callback)](#KafkaProducer+send)

<a name="new_KafkaProducer_new"></a>
### new KafkaProducer(producerConfig)
Create a new KafkaProducer


| Param | Type | Description |
| --- | --- | --- |
| producerConfig | <code>Object</code> | configuration properties for the Kafka client |
| producerConfig.bootstrapBrokers | <code>Array.&lt;{host: string, port:number}&gt;</code> | list of Kafka brokers used to establish the initial connection to the Kafka cluster |
| producerConfig.clientId | <code>string</code> | Identifier string to pass to the Kafka broker when making requests |
| producerConfig.secureConnection | <code>boolean</code> | Indicates whether or not TLS connections are required to communicate with the Kafka cluster |
| producerConfig.tlsOptions | <code>Object</code> | Options to pass to TLS connection @see [NodeJS TLS connect options](https://nodejs.org/docs/latest-v0.12.x/api/tls.html#tls_tls_connect_options_callback) |
| producerConfig.saslRequired | <code>boolean</code> | Indicates whether or not SASL authentication is required to connect to the Kafka cluster |
| producerConfig.saslOptions | <code>Object</code> |  |

<a name="KafkaProducer+send"></a>
### kafkaProducer.send(producerRecord, callback)
Publish a message to the specified topic and partition

**Kind**: instance method of <code>[KafkaProducer](#KafkaProducer)</code>  
**Todo**

- [ ] Implement optional round-robin scheme for choosing partition if not provided in the producerRecord
- [ ] Implement support for choosing partition based on key


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| producerRecord | <code>Object</code> |  |  |
| producerRecord.topic | <code>string</code> |  | The topic this record is being sent to |
| [producerRecord.partition] | <code>number</code> | <code>0</code> | The partition to which the record will be sent |
| [producerRecord.key] | <code>Object</code> | <code></code> | Optional key used to determine the partition to which the record will be sent |
| producerRecord.value | <code>string</code> &#124; <code>Buffer</code> |  | The payload data |
| callback | <code>function</code> |  |  |

<a name="KafkaProducer"></a>
## KafkaProducer ⇐ <code>NetworkClient</code>
A Kafka client that publishes to an [Apache Kafka](http://kafka.apache.org/documentation.html) cluster.
Requires Kafka 0.9.0 or later.

**Kind**: global class  
**Extends:** <code>NetworkClient</code>  

* [KafkaProducer](#KafkaProducer) ⇐ <code>NetworkClient</code>
  * [new KafkaProducer(producerConfig)](#new_KafkaProducer_new)
  * _instance_
    * [.send(producerRecord, callback)](#KafkaProducer+send)
  * _inner_
    * [~producerCallback](#KafkaProducer..producerCallback) : <code>function</code>

<a name="new_KafkaProducer_new"></a>
### new KafkaProducer(producerConfig)
Create a new KafkaProducer


| Param | Type | Description |
| --- | --- | --- |
| producerConfig | <code>Object</code> | configuration properties for the Kafka client |
| producerConfig.bootstrapBrokers | <code>Array.&lt;{host: string, port:number}&gt;</code> | list of Kafka brokers used to establish the initial connection to the Kafka cluster |
| producerConfig.clientId | <code>string</code> | Identifier string to pass to the Kafka broker when making requests |
| producerConfig.secureConnection | <code>boolean</code> | Indicates whether or not TLS connections are required to communicate with the Kafka cluster |
| producerConfig.tlsOptions | <code>Object</code> | Options to pass to TLS connection @see [NodeJS TLS connect options](https://nodejs.org/docs/latest-v0.12.x/api/tls.html#tls_tls_connect_options_callback) |
| producerConfig.saslRequired | <code>boolean</code> | Indicates whether or not SASL authentication is required to connect to the Kafka cluster |
| producerConfig.saslOptions | <code>Object</code> |  |

<a name="KafkaProducer+send"></a>
### kafkaProducer.send(producerRecord, callback)
Publish a message to the specified topic and partition

**Kind**: instance method of <code>[KafkaProducer](#KafkaProducer)</code>  
**Todo**

- [ ] Implement optional round-robin scheme for choosing partition if not provided in the producerRecord
- [ ] Implement support for choosing partition based on key


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| producerRecord | <code>Object</code> |  |  |
| producerRecord.topic | <code>string</code> |  | The topic this record is being sent to |
| [producerRecord.partition] | <code>number</code> | <code>0</code> | The partition to which the record will be sent |
| [producerRecord.key] | <code>Object</code> | <code></code> | Optional key used to determine the partition to which the record will be sent |
| producerRecord.value | <code>string</code> &#124; <code>Buffer</code> |  | The payload data |
| callback | <code>[producerCallback](#KafkaProducer..producerCallback)</code> |  |  |

<a name="KafkaProducer..producerCallback"></a>
### KafkaProducer~producerCallback : <code>function</code>
This callback is displayed as a global member.

**Kind**: inner typedef of <code>[KafkaProducer](#KafkaProducer)</code>  

| Param | Type |
| --- | --- |
| error | <code>Object</code> | 
| message | <code>Object</code> | 

