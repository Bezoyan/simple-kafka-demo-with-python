# Kafka Producer-Consumer Project

A simple Kafka producer and consumer example using Python and Confluent Kafka library. This project demonstrates how to send and receive messages through Kafka topics.

## Features

- **Producer**: Sends order messages to a Kafka topic
- **Consumer**: Receives and processes order messages from the Kafka topic
- **Docker Compose**: Easy Kafka setup using KRaft mode (no Zookeeper required)

## Prerequisites

- Python 3.7+
- Docker and Docker Compose
- pip (Python package manager)

## Installation

1. Clone the repository:
```bash
git clone <your-repository-url>
cd PythonProject
```

2. Create a virtual environment (optional but recommended):
```bash
python -m venv .venv
source .venv/bin/activate  # On macOS/Linux
# or
.venv\Scripts\activate  # On Windows
```

3. Install Python dependencies:
```bash
pip install -r requirements.txt
```

## Usage

### 1. Start Kafka using Docker Compose

```bash
docker-compose up -d
```

This will start a Kafka broker on `localhost:9092` using KRaft mode.

### 2. Run the Consumer

In a terminal window:
```bash
python consumer.py
```

The consumer will start listening for messages on the `orders` topic.

### 3. Run the Producer

In another terminal window:
```bash
python producer.py
```

This will send a sample order message to the `orders` topic.

## Project Structure

```
PythonProject/
├── producer.py           # Kafka producer that sends order messages
├── consumer.py           # Kafka consumer that receives order messages
├── docker-compose.yaml   # Docker Compose configuration for Kafka
├── requirements.txt      # Python dependencies
└── README.md            # This file
```

## How It Works

1. The **producer** creates an order message with:
   - Order ID (UUID)
   - User name
   - Item name
   - Quantity

2. The message is sent to the `orders` topic in Kafka.

3. The **consumer** subscribes to the `orders` topic and processes incoming messages, displaying the order details.

## Stopping the Application

1. Stop the consumer with `Ctrl+C`
2. Stop Kafka:
```bash
docker-compose down
```

## Configuration

- Kafka broker: `localhost:9092`
- Consumer group ID: `order-tracker`
- Topic: `orders`

## License

This is a sample project for learning purposes.
