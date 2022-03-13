# Kafka useful commands

## Create topic
```bash
kafka-topics.sh --create --topic vehicles-live-topic --bootstrap-server pwmini01:9092 --replication-factor 1 --partitions 3
```
