# 🛠 Real-World Examples of Factory Design Pattern in Java

Below are multiple real-world use cases where the Factory Design Pattern is applied.  
Each example shows how we can use a factory to encapsulate object creation and make the system extensible.

---

## 💳 Example 1: Payment Gateway Integration

Suppose you’re building an e-commerce system that allows multiple payment gateways like PayPal, Stripe, and Credit Card processing. The system will use the appropriate payment gateway depending on the user’s selection or regional restrictions

 **gateways:**

- PayPal
- Stripe
- Credit Card

Depending on user selection, the correct payment gateway is used.

```java
interface PaymentGateway {
    void processPayment(double amount);
}

class PayPalGateway implements PaymentGateway {
    @Override
    public void processPayment(double amount) {
        System.out.println("Processing $" + amount + " via PayPal...");
    }
}

class StripeGateway implements PaymentGateway {
    @Override
    public void processPayment(double amount) {
        System.out.println("Processing $" + amount + " via Stripe...");
    }
}

class CreditCardGateway implements PaymentGateway {
    @Override
    public void processPayment(double amount) {
        System.out.println("Processing $" + amount + " via Credit Card...");
    }
}

class PaymentGatewayFactory {
    public static PaymentGateway createPaymentGateway(String type) {
        switch (type.toLowerCase()) {
            case "paypal": return new PayPalGateway();
            case "stripe": return new StripeGateway();
            case "creditcard": return new CreditCardGateway();
            default: throw new IllegalArgumentException("Invalid gateway: " + type);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        PaymentGateway gateway = PaymentGatewayFactory.createPaymentGateway("stripe");
        gateway.processPayment(200.00);
    }
}
```

> [!NOTE]
> Expanding the e-commerce system to include new payment methods becomes easy with this design. Suppose a new payment method, like Bitcoin, is introduced in the future. In that case, you only need to implement a new BitcoinGateway class and extend the PaymentGatewayFactory without altering the existing client code
---

## 📄 Example 2: Document Conversion System

Imagine a software system that allows users to convert documents between different formats like DOCX, PDF, and TXT. The system will utilize the appropriate converter depending on the user’s request.

 **gateways:**

- .DOCX
- .PDF
- .TXT


```java
interface DocumentConverter {
    String convert(String content);
}

class DocxConverter implements DocumentConverter {
    @Override
    public String convert(String content) {
        return content + " [Converted to DOCX]";
    }
}

class PdfConverter implements DocumentConverter {
    @Override
    public String convert(String content) {
        return content + " [Converted to PDF]";
    }
}

class TxtConverter implements DocumentConverter {
    @Override
    public String convert(String content) {
        return content + " [Converted to TXT]";
    }
}

class DocumentConverterFactory {
    public static DocumentConverter createConverter(String type) {
        switch (type.toLowerCase()) {
            case "docx": return new DocxConverter();
            case "pdf": return new PdfConverter();
            case "txt": return new TxtConverter();
            default: throw new IllegalArgumentException("Invalid format: " + type);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        DocumentConverter converter = DocumentConverterFactory.createConverter("pdf");
        System.out.println(converter.convert("My Report"));
    }
}

```
> [!NOTE]
> This design enables the system to accommodate new document formats with ease. If a new format, say RTF, is introduced later, one would only have to implement a new RtfConverter class and update the DocumentConverterFactory without changing the core logic

---

## 📝 Example 3: Logging System

Let’s consider a real-time example of a logging system. Many applications must log messages to destinations like consoles, files, or remote servers

```java
interface Logger {
    void log(String message);
}

class ConsoleLogger implements Logger {
    @Override
    public void log(String message) {
        System.out.println("Console: " + message);
    }
}

class FileLogger implements Logger {
    @Override
    public void log(String message) {
        System.out.println("Writing to file: " + message);
        // (real case: write to file system)
    }
}

class ServerLogger implements Logger {
    @Override
    public void log(String message) {
        System.out.println("Writing to file: " + message);
        // (real case: write to Server log)
    }
}


class LoggerFactory {
    public static Logger createLogger(String type) {
        switch (type.toLowerCase()) {
            case "console": return new ConsoleLogger();
            case "file": return new FileLogger();
            default: throw new IllegalArgumentException("Invalid logger: " + type);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Logger logger = LoggerFactory.createLogger("file");
        logger.log("Hello Logging System!");
    }
}

```

> [!NOTE]
>In this example, we’ve utilized the Factory Design Pattern to easily switch between logging strategies without changing the client code. Suppose in the future, a new requirement emerges, like logging into a database. In that case, we can extend our LoggerFactory to handle the new logger type, keeping the client code and existing logger implementations untouched.

---
## 📢 Example 4: Notification System

Let’s understand a different real-time scenario: a simple system to handle notifications. In this scenario, an application may need to send different types of notifications to users, such as email notifications, SMS notifications, or push notifications.

```java
interface Notification {
    void send(String message);
}

class EmailNotification implements Notification {
    @Override
    public void send(String message) {
        System.out.println("Email: " + message);
    }
}

class SMSNotification implements Notification {
    @Override
    public void send(String message) {
        System.out.println("SMS: " + message);
    }
}

class PushNotification implements Notification {
    @Override
    public void send(String message) {
        System.out.println("Push: " + message);
    }
}

class NotificationFactory {
    public static Notification createNotification(String type) {
        switch (type.toLowerCase()) {
            case "email": return new EmailNotification();
            case "sms": return new SMSNotification();
            case "push": return new PushNotification();
            default: throw new IllegalArgumentException("Invalid notification: " + type);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Notification notification = NotificationFactory.createNotification("sms");
        notification.send("Order shipped successfully!");
    }
}

```

> [!NOTE]
> In this real-time example, the Factory Design Pattern enables us to abstract away the details of creating different notification senders. As a result, if we need to add more notification types in the future, we can easily expand our factory while the client code remains consistent and unaltered

---

## ✍ More Real-Time Applications Examples

- **Configuration Management:**  
  When managing various configurations (like development, staging, and production), a factory can create configuration objects specific to the current environment, abstracting the details from the rest of the application.


- **Game Development:**  
  In game development, a factory pattern can be used to create characters, weapons, or other game elements dynamically based on the game state or user choices.

- **Plugin or Module Systems:**  
  The Factory pattern can be used to instantiate the appropriate plugin based on user actions or configuration files for applications that support plugins or modules.

- **API Integration:**  
  When integrating with various external APIs (like social media, weather services, or geolocation services), a factory can provide the correct API client based on the service required.

- **Object Pooling:**  
  A factory can manage and reuse these objects efficiently when object creation is expensive (like threads or database connections).

---

## Advantages and Disadvantages of Factory Design Pattern

### ✔ Advantages

- **Loose Coupling:**  
  The Factory Pattern decouples the implementation of the product from its use. This means that the client code doesn’t need to know the specifics of how to create the product.

- **Flexibility and Scalability:**  
  Introducing new concrete products without changing the client code is easy. This makes the application more flexible and scalable.

- **Single Responsibility Principle:**  
  The factory class encapsulates the creation logic for the products, adhering to the Single Responsibility Principle. This leads to cleaner, more organized code.

- **Open/Closed Principle:**  
  The Factory Pattern aligns with the Open/Closed Principle as you can introduce new types of products without altering existing factory or client code.

- **Manage Complexity:**  
  It can manage and centralize complex creation logic, especially useful when creating objects requires more than simple instantiation.

- **Control Over Instantiation:**  
  Factories can control how and when objects are created. For instance, you can implement singleton, prototype, or pool patterns within a factory.

### ❌ Disadvantages

- **Complexity:**  
  Introducing a factory pattern can add complexity to the code, especially when a simple object creation would suffice.

- **Indirection:**  
  There’s an extra layer of abstraction, which can sometimes make the code harder to understand and debug, especially for those unfamiliar with the pattern.

- **Overhead:**  
  In performance-critical applications, the additional method call and object creation overhead can be a drawback.

- **Dependency on Factories:**  
  The client code still depends on the factory for creating objects, which can lead to problems like the proliferation of factory classes for complex systems.

- **Refactoring Existing Code:**  
  Integrating the Factory Pattern into existing code that wasn’t designed with this pattern in mind can be challenging and require significant refactoring.

- **Requires Proper Design:**  
  Misuse or incorrect implementation of the Factory Pattern (like using too many factories or incorrect abstraction) can lead to maintenance issues and increase the