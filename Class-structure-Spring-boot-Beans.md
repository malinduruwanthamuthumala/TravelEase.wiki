To map the MongoDB data structure to Spring Boot classes, you can use Java classes annotated with Spring Data MongoDB annotations like `@Document`, `@Id`, and `@Field`. Below is a basic outline of how these classes might look based on the data structure described earlier.

### 1. **User Class**
```java
import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.mapping.Document;
import java.time.LocalDateTime;

@Document(collection = "users")
public class User {

    @Id
    private String id;
    private String username;
    private String passwordHash;
    private String email;
    private String role;
    private LocalDateTime createdAt;
    private LocalDateTime lastLogin;

    // Getters and Setters
}
```

### 2. **TravelAgent Class**
```java
import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.mapping.Document;
import java.util.List;

@Document(collection = "travel_agents")
public class TravelAgent {

    @Id
    private String id;
    private String name;
    private String agentId;
    private Contact contact;
    private List<String> trips;
    private LocalDateTime createdAt;

    // Getters and Setters
}

class Contact {
    private String phone;
    private String email;
    private String address;

    // Getters and Setters
}
```

### 3. **Trip Class**
```java
import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.mapping.Document;
import java.time.LocalDateTime;
import java.util.List;

@Document(collection = "trips")
public class Trip {

    @Id
    private String id;
    private String tripId;
    private String title;
    private String description;
    private LocalDateTime startDate;
    private LocalDateTime endDate;
    private Double price;
    private String currency;
    private Integer availableSeats;
    private Integer bookedSeats;
    private List<Location> locations;
    private String agentId;
    private LocalDateTime createdAt;

    // Getters and Setters
}

class Location {
    private String locationId;
    private String name;
    private String description;

    // Getters and Setters
}
```

### 4. **Booking Class**
```java
import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.mapping.Document;
import java.time.LocalDateTime;

@Document(collection = "bookings")
public class Booking {

    @Id
    private String id;
    private String bookingId;
    private String tripId;
    private String userId;
    private LocalDateTime bookingDate;
    private Double totalAmount;
    private String currency;
    private String status;
    private PaymentDetails paymentDetails;

    // Getters and Setters
}

class PaymentDetails {
    private String method;
    private String transactionId;

    // Getters and Setters
}
```

### 5. **Location Class (If Not Embedded)**
```java
import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.mapping.Document;

@Document(collection = "locations")
public class Location {

    @Id
    private String id;
    private String locationId;
    private String name;
    private String country;
    private String description;

    // Getters and Setters
}
```

### Key Points:
- **Document Annotation**: `@Document` is used to map the class to a MongoDB collection.
- **Id Annotation**: `@Id` marks the field as the primary identifier for the document in MongoDB.
- **Embedded Documents**: You can embed related documents as sub-classes (e.g., `Contact` and `Location` within `TravelAgent` and `Trip`), or you can reference them by their IDs.
- **Data Types**: Use appropriate data types like `LocalDateTime` for date fields, `Double` for price, and `List<String>` for storing lists of IDs.

These classes will allow you to easily interact with your MongoDB collections using Spring Data MongoDB's repository interfaces, enabling CRUD operations, custom queries, and more.