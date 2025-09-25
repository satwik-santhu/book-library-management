# Library Management System

A comprehensive Spring Boot REST API application for managing library operations including user management, book inventory, transactions, reviews, memberships, and deliveries.

## Features

- **User Management**: Registration and authentication
- **Book Management**: Add and retrieve books
- **Transaction Management**: Borrow and return books
- **Review System**: Add reviews for books
- **Membership Management**: Create and cancel memberships
- **Delivery Tracking**: Track book delivery status

## Technology Stack

- **Java 11**
- **Spring Boot 2.7.10**
- **Spring Data JPA**
- **Spring Security**
- **MySQL 8**
- **Maven**
- **Lombok**

## Prerequisites

- Java 11 or higher
- Maven 3.6+
- MySQL 8.0+
- Git

## Database Setup

1. Install MySQL and start the service
2. Create a database named `librarydb`:
   ```sql
   CREATE DATABASE librarydb;
   ```
3. Update database credentials in `src/main/resources/application.properties` if needed:
   ```properties
   spring.datasource.username=root
   spring.datasource.password=your_password
   ```

## Installation & Running

### Clone the Repository
```bash
git clone https://github.com/your-username/library-management-system.git
cd library-management-system
```

### Using Maven
```bash
# Clean and compile
mvn clean compile

# Run the application
mvn spring-boot:run
```

### Using Java directly
```bash
# If Maven is not installed, compile and run:
mvn clean package
java -jar target/library-management-1.0-SNAPSHOT.jar
```

### Using IDE
- Import the project into IntelliJ IDEA, Eclipse, or VS Code
- Run the main class: `LibraryManagementApplication.java`

## Application Access

The application runs on `http://localhost:8080`

## API Endpoints

### User Management
- **POST** `/users/register` - Register a new user
- **GET** `/users/` - Welcome message

### Book Management
- **POST** `/books/add` - Add a new book
- **GET** `/books/{id}` - Get book details by ID

### Transactions
- **POST** `/transactions/borrow?userId={id}&bookId={id}` - Borrow a book
- **POST** `/transactions/return?userId={id}&bookId={id}` - Return a book

### Reviews
- **POST** `/reviews/add` - Add a book review

### Memberships
- **POST** `/memberships/create?userId={id}` - Create membership
- **POST** `/memberships/cancel?userId={id}` - Cancel membership

### Deliveries
- **POST** `/deliveries/add?transactionId={id}` - Add delivery
- **GET** `/deliveries/status/{id}` - Get delivery status

## API Usage Examples

### Register a User (PowerShell)
```powershell
Invoke-RestMethod -Uri "http://localhost:8080/users/register" -Method POST -ContentType "application/json" -Body '{"name":"John Doe","email":"john@example.com","password":"password123"}'
```

### Add a Book (PowerShell)
```powershell
Invoke-RestMethod -Uri "http://localhost:8080/books/add" -Method POST -ContentType "application/json" -Body '{"title":"Java Programming","author":"Author Name","category":"Programming","price":29.99}'
```

### Register a User (curl)
```bash
curl -X POST http://localhost:8080/users/register \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john@example.com","password":"password123"}'
```

### Add a Book (curl)
```bash
curl -X POST http://localhost:8080/books/add \
  -H "Content-Type: application/json" \
  -d '{"title":"Java Programming","author":"Author Name","category":"Programming","price":29.99}'
```

## Testing with Postman

1. Download and install [Postman](https://www.postman.com/)
2. Create a new collection for "Library Management System"
3. Add requests for each endpoint with appropriate HTTP methods and JSON payloads

### Sample JSON Payloads

**User Registration:**
```json
{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "password123"
}
```

**Add Book:**
```json
{
    "title": "Java Programming",
    "author": "Author Name",
    "category": "Programming",
    "price": 29.99
}
```

**Add Review:**
```json
{
    "userId": 1,
    "bookId": 1,
    "reviewText": "Great book! Highly recommended."
}
```

## Project Structure

```
src/
├── main/
│   ├── java/com/librarymanagement/
│   │   ├── LibraryManagementApplication.java
│   │   ├── config/
│   │   │   └── SecurityConfig.java
│   │   ├── controller/
│   │   │   ├── BookController.java
│   │   │   ├── DeliveryController.java
│   │   │   ├── MembershipController.java
│   │   │   ├── ReviewController.java
│   │   │   ├── TransactionController.java
│   │   │   └── UserController.java
│   │   ├── dto/
│   │   │   ├── BookDTO.java
│   │   │   ├── DeliveryDTO.java
│   │   │   ├── MembershipDTO.java
│   │   │   ├── ReviewDTO.java
│   │   │   ├── TransactionDTO.java
│   │   │   └── UserDTO.java
│   │   ├── entity/
│   │   │   ├── Book.java
│   │   │   ├── BookDelivery.java
│   │   │   ├── Membership.java
│   │   │   ├── Review.java
│   │   │   ├── Transaction.java
│   │   │   └── User.java
│   │   ├── exception/
│   │   │   ├── DuplicateEntryException.java
│   │   │   ├── InvalidOperationException.java
│   │   │   └── ResourceNotFoundException.java
│   │   ├── repository/
│   │   │   ├── BookRepository.java
│   │   │   ├── DeliveryRepository.java
│   │   │   ├── MembershipRepository.java
│   │   │   ├── ReviewRepository.java
│   │   │   ├── TransactionRepository.java
│   │   │   └── UserRepository.java
│   │   └── service/
│   │       ├── BookService.java
│   │       ├── DeliveryService.java
│   │       ├── MembershipService.java
│   │       ├── ReviewService.java
│   │       ├── TransactionService.java
│   │       └── UserService.java
│   └── resources/
│       └── application.properties
```

## Database Schema

The application automatically creates the following tables:
- `user` - User information
- `book` - Book inventory
- `transaction` - Borrow/return records
- `review` - Book reviews
- `membership` - User memberships
- `book_delivery` - Delivery tracking

## Security Configuration

- CSRF is disabled for API testing
- All endpoints are publicly accessible (configured in SecurityConfig)
- Form login and HTTP Basic authentication are disabled

## Troubleshooting

### Common Issues

1. **Database Connection Error**
   - Ensure MySQL is running on port 3306
   - Verify database credentials in `application.properties`
   - Create the `librarydb` database

2. **Port 8080 Already in Use**
   - Add `server.port=8081` to `application.properties`

3. **Maven Build Issues**
   - Run `mvn clean install` to resolve dependencies
   - Ensure Java 11 is installed and configured

4. **404 Error in Browser**
   - The application is a REST API, not a web application
   - Use Postman or PowerShell commands to test endpoints
   - Only GET endpoints work directly in browser

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Commit your changes: `git commit -am 'Add new feature'`
4. Push to the branch: `git push origin feature-name`
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Contact

- **Author**: Satwik
- **Email**: your.email@example.com
- **GitHub**: https://github.com/your-username

## Future Enhancements

- [ ] Add user authentication and authorization
- [ ] Implement book search and filtering
- [ ] Add pagination for large datasets
- [ ] Create a web frontend using React/Angular
- [ ] Add email notifications for due dates
- [ ] Implement fine calculation for overdue books
- [ ] Add book reservation system
- [ ] Create admin dashboard
- [ ] Add API documentation with Swagger
- [ ] Implement unit and integration tests