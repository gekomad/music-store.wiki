### create topics

    kafka-topics --create --zookeeper localhost:2181 --replication-factor 1 --partitions 3 --topic artistTopic1
    
in production environment set --replication-factor 2

### external resources

[How to choose the number of topics/partitions in a Kafka cluster?](https://www.confluent.io/blog/how-to-choose-the-number-of-topicspartitions-in-a-kafka-cluster)