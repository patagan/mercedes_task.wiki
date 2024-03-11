# Quick start

## Prerequisites
To just start the project and play with it you will need:
- Docker Desktop for Mac and Windows
- Docker Compose for Linux

## Installation

1. Clone the repository.
2. Navigate to mercedes_task: `cd mercedes_task`.
2. Run `docker-compose up -d`.
3. Application will be available on http://localhost:4200
4. Swagger API will be available on http://localhost:8080/swagger-ui/index.html

# Car Management App

## Introduction
The Car Management App is an Angular-based application for managing Car configurations. It allows users to perform various operations on vehicle configurations, such as adding new car configurations, updating existing ones, and viewing vehicle details.

## Technologies Used
- Angular 17
- PrimeNG

## Features
- Add new Mercedes vehicles
- Update existing vehicles
- Delete vehicles
- View vehicle details

## Getting Started

### Prerequisites
- Node.js and npm
- Angular CLI
- Docker Desktop (for Docker Compose)

### Installation
1. Clone the repository.
2. Navigate to mercedes_task/car-management-app: `cd mercedes_task/car-management-app`.
3. Install dependencies: `npm install`.
4. Start the Angular development server: `ng serve`.
5. Application will be available on http://localhost:4200

## Usage
1. **Add New Vehicles**: Click on the "New" button and fill in the required details.
2. **Update Vehicles**: Select a configuration from the list and click on the "Edit" button to update its details.
3. **Delete Vehicles**: Select a configuration from the list and click on the "Delete" button to remove it.

# Mercedes-KFZ

## Introduction
Mercedes-KFZ is a Java-based application for managing car inventory. It provides functionality to add, update, delete, and view details of cars.

## Technologies Used
- Java 17
- Gradle

## Features
- Add CRUD endpoint to manage car configurations
- User login and registration

## Getting Started
### Prerequisites
- Java Development Kit (JDK) 17
- Docker Desktop (for Docker Compose)

### Installation
1. Clone the repository.
2. Navigate to the `mercedes_task/mercedes-kfz` directory: `cd mercedes_task/mercedes-kfz`.
3. Build the application using Gradle: `./gradlew build`.
4. Run the application: `java -jar build/libs/mercedes-kfz-0.0.1-SNAPSHOT.jar`.
5. Swagger API will be available on http://localhost:8080/swagger-ui/index.html



