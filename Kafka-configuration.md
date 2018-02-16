### create topics:

    kafka-topics --create --zookeeper localhost:2181 --replication-factor 1 --partitions 3 --topic artistTopic1
    
in production environment set --replication-factor 2