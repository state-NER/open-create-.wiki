 # Container Storage

## Overview
Container Storage is an advanced, professional storage system designed to hold large amounts of data in containers. It combines the benefits of databases and cloud storage to provide high performance, scalability, flexibility, and ease of integration with existing systems.

## Features
- **High Performance**: Low latency and high throughput for data operations.
- **Scalability**: Designed to handle large amounts of data efficiently.
- **Flexibility**: Supports various types of data storage, including account creation, login information, and credit card details.
- **User and Admin Versions**: Separate storage versions for users and administrators.
- **Timestamped Data Entries**: Each data entry is timestamped for easy tracking.
- **Container Management**: Create, delete, list containers, and manage container keys.
- **HTML Integration**: Easy integration with HTML for data retrieval and interaction.

## Installation
To install Container Storage, use the following command:

## Usage

### Creating a Container
```javascript
const { ContainerStorage, UserStorage, AdminStorage } = require('container-storage');

const storage = new ContainerStorage();
storage.createContainer("images");