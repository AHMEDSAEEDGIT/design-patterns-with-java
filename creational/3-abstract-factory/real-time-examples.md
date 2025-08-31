# 🔗 Real Time Examples of Abstract Factory

- [Furniture Shop](real-time-examples.md#--furniture-shop)  
- [Payment Gateways in E-commerce](real-time-examples.md#--payment-gateways-in-e-commerce)  
- [Vehicle Manufacturing Company](real-time-examples.md#-vehicle-manufacturing-company)  
- [Cross-Platform UI Development](real-time-examples.md#cross-platform-application-configuration)  
- [Managing Connections to Different Types of Databases](real-time-examples.md#managing-connections-to-different-types-of-databases)  
- [Advantages and Disadvantages](real-time-examples.md#advantages-of-abstract-factory-design-pattern)  


---
## 🪑  Furniture Shop

A furniture shop offers **Modern** and **Vintage** products.  
We use the **Abstract Factory Pattern** to ensure related furniture objects (Chair, Sofa) are created consistently without mixing styles.

### Implementation 

**Abstract products**
```java
interface Chair {
    void sitOn();
}

interface Sofa {
    void layOn();
}
```


**Concrete Products**
```java
// Concrete Products for Modern Style
class ModernChair implements Chair {
    @Override
    public void sitOn() {
        System.out.println("Sitting on a modern chair.");
    }
}

class ModernSofa implements Sofa {
    @Override
    public void layOn() {
        System.out.println("Laying on a modern sofa.");
    }
}

// Concrete Products for Vintage Style
class VintageChair implements Chair {
    @Override
    public void sitOn() {
        System.out.println("Sitting on a vintage chair.");
    }
}

class VintageSofa implements Sofa {
    @Override
    public void layOn() {
        System.out.println("Laying on a vintage sofa.");
    }
}

```

**Abstract Factory**
```java
interface FurnitureFactory {
    Chair createChair();
    Sofa createSofa();
}
```


**Concrete Factories**
```java
class ModernFurnitureFactory implements FurnitureFactory {
    @Override
    public Chair createChair() { return new ModernChair(); }
    @Override
    public Sofa createSofa() { return new ModernSofa(); }
}

class VintageFurnitureFactory implements FurnitureFactory {
    @Override
    public Chair createChair() { return new VintageChair(); }
    @Override
    public Sofa createSofa() { return new VintageSofa(); }
}
```

**Client Code**
```java
class FurnitureShop {
    private final Chair chair;
    private final Sofa sofa;

    public FurnitureShop(FurnitureFactory factory) {
        chair = factory.createChair();
        sofa = factory.createSofa();
    }

    public void showProducts() {
        chair.sitOn();
        sofa.layOn();
    }
}

// Test Program
public class Main {
    public static void main(String[] args) {
        System.out.println("Order for Modern Furniture:");
        FurnitureShop modernShop = new FurnitureShop(new ModernFurnitureFactory());
        modernShop.showProducts();

        System.out.println("\nOrder for Vintage Furniture:");
        FurnitureShop vintageShop = new FurnitureShop(new VintageFurnitureFactory());
        vintageShop.showProducts();
    }
}
```

**Output**
```css
Order for Modern Furniture:
Sitting on a modern chair.
Laying on a modern sofa.

Order for Vintage Furniture:
Sitting on a vintage chair.
Laying on a vintage sofa.
```

---

## 💳  Payment Gateways in E-commerce


Let’s consider a scenario where financial software needs to process payments using different methods, such as **Credit Card** and **PayPal**. The **Abstract Factory** pattern can help create families of related objects to process payments with each method, considering operations like payment authorization and transfer
### Implementation


**Abstract products**
```java
interface PaymentAuthorization {
    boolean authorizePayment(double amount);
}

interface PaymentTransfer {
    boolean transfer(double amount);
}

```
**Concrete Products**

```java
// Concrete Products for Credit Card
class CreditCardAuthorization implements PaymentAuthorization {
    @Override
    public boolean authorizePayment(double amount) {
        System.out.println("Authorizing payment of " + amount + " via Credit Card...");
        return true;
    }
}

class CreditCardTransfer implements PaymentTransfer {
    @Override
    public boolean transfer(double amount) {
        System.out.println("Transferring payment of " + amount + " via Credit Card...");
        return true;
    }
}

// Concrete Products for PayPal
class PayPalAuthorization implements PaymentAuthorization {
    @Override
    public boolean authorizePayment(double amount) {
        System.out.println("Authorizing payment of " + amount + " via PayPal...");
        return true;
    }
}

class PayPalTransfer implements PaymentTransfer {
    @Override
    public boolean transfer(double amount) {
        System.out.println("Transferring payment of " + amount + " via PayPal...");
        return true;
    }
}

```
**Abstract Factory**

```java
interface PaymentFactory {
    PaymentAuthorization createAuthorization();
    PaymentTransfer createTransfer();
}

```
**Concrete Factories**

```java
class CreditCardPaymentFactory implements PaymentFactory {
    @Override
    public PaymentAuthorization createAuthorization() { return new CreditCardAuthorization(); }
    @Override
    public PaymentTransfer createTransfer() { return new CreditCardTransfer(); }
}

class PayPalPaymentFactory implements PaymentFactory {
    @Override
    public PaymentAuthorization createAuthorization() { return new PayPalAuthorization(); }
    @Override
    public PaymentTransfer createTransfer() { return new PayPalTransfer(); }
}

```
**Client Code**

```java
class PaymentProcessor {
    private final PaymentAuthorization authorization;
    private final PaymentTransfer transfer;

    public PaymentProcessor(PaymentFactory factory) {
        authorization = factory.createAuthorization();
        transfer = factory.createTransfer();
    }

    public boolean processPayment(double amount) {
        if (authorization.authorizePayment(amount)) {
            return transfer.transfer(amount);
        }
        return false;
    }
}

// Test Program
public class Main {
    public static void main(String[] args) {
        System.out.println("Processing payment using Credit Card:");
        PaymentProcessor creditCardProcessor = new PaymentProcessor(new CreditCardPaymentFactory());
        creditCardProcessor.processPayment(100.00);

        System.out.println("\nProcessing payment using PayPal:");
        PaymentProcessor payPalProcessor = new PaymentProcessor(new PayPalPaymentFactory());
        payPalProcessor.processPayment(100.00);
    }
}
```

---


## ⚙ Vehicle Manufacturing Company
Let’s take the example of a vehicle manufacturing company that produces **cars** and **trucks**. These vehicles can either be **electric** or **gas-powered**. The company needs a system to create different parts (e.g., engine and tires) based on the type of vehicle and its power source. Let us see how we can implement the above example using the Abstract Factory Design Pattern

### implementaion

**Abstract products**
```java
interface Engine {
    String getEngineType();
}

interface Tire {
    String getTireType();
}

```
**Concrete Products**

```java
// Concrete Products for Electric Car
class ElectricCarEngine implements Engine {
    @Override
    public String getEngineType() {
        return "Electric Car Engine";
    }
}

class ElectricCarTire implements Tire {
    @Override
    public String getTireType() {
        return "Electric Car Tire";
    }
}


// Concrete Products for Gas Car
class GasCarEngine implements Engine {
    @Override
    public String getEngineType() {
        return "Gas Car Engine";
    }
}

class GasCarTire implements Tire {
    @Override
    public String getTireType() {
        return "Gas Car Tire";
    }
}


// Concrete Products for Electric Truck
class ElectricTruckEngine implements Engine {
    @Override
    public String getEngineType() {
        return "Electric Truck Engine";
    }
}

class ElectricTruckTire implements Tire {
    @Override
    public String getTireType() {
        return "Electric Truck Tire";
    }
}


// Concrete Products for Gas Truck
class GasTruckEngine implements Engine {
    @Override
    public String getEngineType() {
        return "Gas Truck Engine";
    }
}

class GasTruckTire implements Tire {
    @Override
    public String getTireType() {
        return "Gas Truck Tire";
    }
}

```
**Abstract Factory**

```java
interface VehicleFactory {
    Engine createEngine();
    Tire createTire();
}

```
**Concrete Factories**

```java
// Concrete Factories
class ElectricCarFactory implements VehicleFactory {
    @Override
    public Engine createEngine() {
        return new ElectricCarEngine();
    }
    @Override
    public Tire createTire() {
        return new ElectricCarTire();
    }
}

class GasCarFactory implements VehicleFactory {
    @Override
    public Engine createEngine() {
        return new GasCarEngine();
    }
    @Override
    public Tire createTire() {
        return new GasCarTire();
    }
}

class ElectricTruckFactory implements VehicleFactory {
    @Override
    public Engine createEngine() {
        return new ElectricTruckEngine();
    }
    @Override
    public Tire createTire() {
        return new ElectricTruckTire();
    }
}

class GasTruckFactory implements VehicleFactory {
    @Override
    public Engine createEngine() {
        return new GasTruckEngine();
    }
    @Override
    public Tire createTire() {
        return new GasTruckTire();
    }
}

```
**Client Code**

```java
// Client
class VehicleManufacturingPlant {
    private final Engine engine;
    private final Tire tire;

    public VehicleManufacturingPlant(VehicleFactory factory) {
        this.engine = factory.createEngine();
        this.tire = factory.createTire();
    }

    public void describeVehicle() {
        System.out.println("Vehicle with Engine: " + engine.getEngineType()
                + " and Tire: " + tire.getTireType());
    }
}

// Testing
public class Main {
    public static void main(String[] args) {
        VehicleFactory electricCarFactory = new ElectricCarFactory();
        VehicleManufacturingPlant electricCarPlant = new VehicleManufacturingPlant(electricCarFactory);
        electricCarPlant.describeVehicle();

        VehicleFactory gasTruckFactory = new GasTruckFactory();
        VehicleManufacturingPlant gasTruckPlant = new VehicleManufacturingPlant(gasTruckFactory);
        gasTruckPlant.describeVehicle();
    }
}

```


**Output**

```css
Vehicle with Engine: Electric Car Engine and Tire: Electric Car Tire
Vehicle with Engine: Gas Truck Engine and Tire: Gas Truck Tire
```

---

## Cross-Platform Application Configuration

Imagine you’re developing a cross-platform application that will run on both **Android** and **iOS**. Each platform has its own unique **settings**, **services**, and **notification** mechanisms. You can utilize the Abstract Factory pattern to avoid tight coupling with platform-specific implementations. Let us see how we can implement the above example using the Abstract Factory Design Pattern

### implementaion


**Abstract products**
```java
interface NotificationService {
    void notify(String message);
}

interface Settings {
    String getSetting(String key);
}

```
**Concrete Products**

```java

//concrete products for andriod
class AndroidNotificationService implements NotificationService {
    @Override
    public void notify(String message) { System.out.println("Android notification: " + message); }
}

class AndroidSettings implements Settings {
    @Override
    public String getSetting(String key) { return "Android setting value for " + key; }
}


// Concrete Products for iOS
class IOSNotificationService implements NotificationService {
    @Override
    public void notify(String message) { System.out.println("iOS notification: " + message); }
}

class IOSSettings implements Settings {
    @Override
    public String getSetting(String key) { return "iOS setting value for " + key; }
}



```
**Abstract Factory**

```java
interface PlatformFactory {
    NotificationService createNotificationService();
    Settings createSettings();
}
```
**Concrete Factories**

```java
class AndroidFactory implements PlatformFactory {
    @Override
    public NotificationService createNotificationService() {return new AndroidNotificationService();}

    @Override
    public Settings createSettings() {return new AndroidSettings();}
}

class IOSFactory implements PlatformFactory {
    @Override
    public NotificationService createNotificationService() { return new IOSNotificationService();}

    @Override
    public Settings createSettings() {return new IOSSettings();}
}
```
**Client Code**

```java
class ApplicationConfigurator {
    private final NotificationService notificationService;
    private final Settings settings;

    public ApplicationConfigurator(PlatformFactory factory) {
        this.notificationService = factory.createNotificationService();
        this.settings = factory.createSettings();
    }

    public void runSampleOperations() {
        String usernameSetting = settings.getSetting("Username");
        System.out.println("Retrieved setting: " + usernameSetting);
        notificationService.notify("App started!");
    }
}

// Testing the Abstract Factory Design Pattern
public class Main {
    public static void main(String[] args) {
        PlatformFactory platformFactory;

        // For simplicity, we’ll choose based on system property
        String osName = System.getProperty("os.name").toLowerCase();
        if (osName.contains("mac") || osName.contains("nix") || osName.contains("nux")) {
            platformFactory = new IOSFactory(); // treating Unix/Mac/Linux as iOS
        } else {
            platformFactory = new AndroidFactory();
        }

        ApplicationConfigurator appConfigurator = new ApplicationConfigurator(platformFactory);
        appConfigurator.runSampleOperations();
    }
}

```

**Output Android Factory**

```css
Retrieved setting: Android setting value for Username
Android notification: App started!
```

**on Linux/Mac → iOS Factory**

```css
Retrieved setting: iOS setting value for Username
iOS notification: App started!
```
---
## Managing Connections to Different Types of Databases


Let’s understand another real-time scenario: managing connections to different types of databases like **MySQL** and **Oracle**. In a large organization, various applications might need different types of database connections, but they all require certain operations like **ExecuteCommand** and **CreateConnection**. Let us see how we can implement the above example using the Abstract Factory Design Pattern

### implementaion


**Abstract products**
```java
interface ICommand {
    void execute(String query);
}

interface IConnection {
    void openConnection();
}

```
**Concrete Products**

```java

// Concrete Products for MySQL
class MySQLCommand implements ICommand {
    @Override
    public void execute(String query) { System.out.println("MySQL executing command: " + query); }
}

class MySQLConnection implements IConnection {
    @Override
    public void openConnection() { System.out.println("MySQL connection opened."); }
}

// Concrete Products for Oracle
class OracleCommand implements ICommand {
    @Override
    public void execute(String query) {  System.out.println("Oracle executing command: " + query); }
}

class OracleConnection implements IConnection {
    @Override
    public void openConnection() {  System.out.println("Oracle connection opened.");  }
}



```
**Abstract Factory**

```java
interface IDatabaseFactory {
    ICommand createCommand();
    IConnection createConnection();
}

```
**Concrete Factories**

```java
class MySQLFactory implements IDatabaseFactory {
    @Override
    public ICommand createCommand() {
        return new MySQLCommand();
    }

    @Override
    public IConnection createConnection() { return new MySQLConnection(); }
}

class OracleFactory implements IDatabaseFactory {
    @Override
    public ICommand createCommand() { return new OracleCommand(); }

    @Override
    public IConnection createConnection() { return new OracleConnection(); }
}

```
**Client Code**

```java
class DatabaseManager {
    private final ICommand command;
    private final IConnection connection;

    public DatabaseManager(IDatabaseFactory factory) {
        this.command = factory.createCommand();
        this.connection = factory.createConnection();
    }

    public void performDatabaseOperations(String query) {
        connection.openConnection();
        command.execute(query);
    }
}

// Testing the Abstract Factory Design Pattern
public class Main {
    public static void main(String[] args) {
        System.out.println("Using MySQL:");
        IDatabaseFactory sqlFactory = new MySQLFactory();
        DatabaseManager sqlManager = new DatabaseManager(sqlFactory);
        sqlManager.performDatabaseOperations("SELECT * FROM Users");

        System.out.println("\nUsing Oracle:");
        IDatabaseFactory oracleFactory = new OracleFactory();
        DatabaseManager oracleManager = new DatabaseManager(oracleFactory);
        oracleManager.performDatabaseOperations("SELECT * FROM Employees");
    }
}


```

**Output Android Factory**

```css
Using MySQL :
MySQL connection opened.
MySQL executing command: SELECT * FROM Users

Using Oracle:
Oracle connection opened.
Oracle executing command: SELECT * FROM Employees

```

---
## Advantages of Abstract Factory Design Pattern:
- **Consistency**: The pattern ensures that the created families of products are consistent and compatible. When you get a product from the factory, it’s guaranteed to work with the other products from the same family.
- **Separation of Concerns**: The creation logic of the products is isolated from the client code. This separation makes the system architecture cleaner and easier to maintain.
- **Flexibility**: By decoupling the client code from concrete product classes, you can change or extend the types of products the factory creates without altering client code.
- **Scalability**: It’s easy to introduce new product families or variants by simply extending the existing factories or adding new ones. This makes the system scalable in terms of product variations.
- **Exchangeability**: Client applications can switch between product families at runtime, allowing dynamic behavior based on configurations or environments.
## Disadvantages of Abstract Factory Design Pattern:
- **Complexity**: Introducing new classes and interfaces for factories and products can increase the system’s complexity, especially when many product families exist.
- **Factory Proliferation**: A new concrete factory must be created for each new family of products. This can lead to a proliferation of factory classes.
- **Change Requires Subclassing**: Introducing a new product across all families may require changes to the abstract factory interface and potentially all of its concrete subclasses, violating the open/closed principle.
- **Initialization Overhead**: The initialization process can be slightly heavier, especially when the system must decide between multiple product families during runtime.
- **Indirection**: While the pattern helps achieve decoupling, it also introduces another layer of abstraction, making the system harder to understand for newcomers.
