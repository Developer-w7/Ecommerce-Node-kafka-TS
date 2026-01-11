# Ecommerce-Node-Kafka-TS

A scalable e-commerce platform built with Node.js, Apache Kafka, and TypeScript, featuring microservices architecture and event-driven design.

## Description

This project demonstrates a modern e-commerce system using Node.js for backend services, Apache Kafka for asynchronous communication between services, and TypeScript for type safety and better developer experience. The architecture follows microservices principles with event-driven communication.

## Features

- **Microservices Architecture**: Modular services for different business domains
- **Event-Driven Communication**: Apache Kafka for reliable message passing
- **TypeScript Integration**: Full type safety across the application
- **Scalable Design**: Built to handle high traffic and complex workflows
- **RESTful APIs**: Clean API endpoints for client interactions
- **Database Integration**: Support for multiple data stores
- **Authentication & Authorization**: Secure user management
- **Order Management**: Complete order lifecycle handling
- **Inventory Management**: Real-time stock tracking
- **Payment Processing**: Integration with payment gateways

## Tech Stack

- **Backend**: Node.js, Express.js
- **Language**: TypeScript
- **Message Broker**: Apache Kafka
- **Database**: PostgreSQL / MongoDB (configurable)
- **Authentication**: JWT
- **Testing**: Jest, Supertest
- **Containerization**: Docker
- **Orchestration**: Docker Compose / Kubernetes

## Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Docker and Docker Compose
- Apache Kafka (via Docker or local installation)

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/ecommerce-node-kafka-ts.git
   cd ecommerce-node-kafka-ts
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables:
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

4. Start infrastructure services:
   ```bash
   docker-compose up -d kafka zookeeper database
   ```

5. Run database migrations:
   ```bash
   npm run migrate
   ```

6. Build and start the application:
   ```bash
   npm run build
   npm start
   ```

## Usage

### Development
```bash
npm run dev
```

### Testing
```bash
npm test
```

### Production
```bash
npm run build
npm start
```

## API Endpoints

- `GET /api/products` - List products
- `POST /api/products` - Create product
- `GET /api/orders` - List orders
- `POST /api/orders` - Create order
- `POST /api/auth/login` - User login
- `POST /api/auth/register` - User registration

## Architecture

The system consists of multiple microservices:

- **API Gateway**: Entry point for all client requests
- **User Service**: Handles user management and authentication
- **Product Service**: Manages product catalog and inventory
- **Order Service**: Processes orders and payments
- **Notification Service**: Sends emails and push notifications

Services communicate asynchronously via Kafka topics for events like order placement, inventory updates, and user registrations.

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contact

For questions or support, please open an issue on GitHub.
