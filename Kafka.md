# Kafka useful commands

## Create topic
```bash
kafka-topics.sh --create --topic vehicles-live-topic --bootstrap-server pwmini01:9092 \ 
--replication-factor 1 --partitions 3
```

## List of topics
```bash
kafka-topics.sh --bootstrap-server=pwmini01:9092 --list
```

```bash
kafka-topics.sh --zookeeper pwmini01:2181 --list
```

## Read messages from topic
```bash
kafka-console-consumer.sh --bootstrap-server pwmini01:9092 --topic vehicles-live-topic --from-beginning
```


