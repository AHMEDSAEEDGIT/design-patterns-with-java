# Factory Method Design Pattern – Real-World Examples (Java)

The **Factory Method Design** Pattern is widely applicable in real-world applications where the system needs to instantiate different implementations of a common interface, depending on context, configuration, or user input.

Below are some **real-time examples** (converted from C# into Java for consistency).

1. Notification System
2. Document Format Converters
3. Report Generators
4. Payment Gateway Integration
5. Logistics Application

---

## 1.Notification System

Suppose an application needs to send notifications to users, and the notification mode can be Email, SMS, or Push Notification. Using the Factory Method pattern, you can easily create a suitable notifier based on user preferences or conditions

**Product**
```java
public interface Notifier {
    void sendNotification(String message);
}

public class EmailNotifier implements Notifier {
    @Override
    public void sendNotification(String message) {
        System.out.println("Sending Email: " + message);
    }
}

public class SMSNotifier implements Notifier {
    @Override
    public void sendNotification(String message) {
        System.out.println("Sending SMS: " + message);
    }
}

public class PushNotifier implements Notifier {
    @Override
    public void sendNotification(String message) {
        System.out.println("Sending Push Notification: " + message);
    }
}

```

**Factory**
```java
public abstract class NotifierFactory {
    public abstract Notifier createNotifier();
}

public class EmailNotifierFactory extends NotifierFactory {
    @Override
    public Notifier createNotifier() {
        return new EmailNotifier();
    }
}

public class SMSNotifierFactory extends NotifierFactory {
    @Override
    public Notifier createNotifier() {
        return new SMSNotifier();
    }
}

public class PushNotifierFactory extends NotifierFactory {
    @Override
    public Notifier createNotifier() {
        return new PushNotifier();
    }
}
```
**Client**
```java
public class NotificationSystem {
    public void notifyUser(NotifierFactory factory, String message) {
        Notifier notifier = factory.createNotifier();
        notifier.sendNotification(message);
    }

    public static void main(String[] args) {
        NotificationSystem system = new NotificationSystem();
        system.notifyUser(new EmailNotifierFactory(), "This is an email!");
        system.notifyUser(new SMSNotifierFactory(), "This is an SMS!");
        system.notifyUser(new PushNotifierFactory(), "This is a push notification!");
    }
}
```
---
## 2.Document Format Converters
Document Format Converters. Imagine a document management system where users can export documents into formats such as PDF, DOCX, or TXT. Using the Factory Method pattern, you can instantiate the right converter based on the desired output format


**Product**
```java
public interface DocumentConverter {
    void convert(String inputFile, String outputFile);
}

public class PdfConverter implements DocumentConverter {
    @Override
    public void convert(String inputFile, String outputFile) {
        System.out.println("Converting " + inputFile + " to PDF as " + outputFile);
    }
}

public class DocxConverter implements DocumentConverter {
    @Override
    public void convert(String inputFile, String outputFile) {
        System.out.println("Converting " + inputFile + " to DOCX as " + outputFile);
    }
}

public class TxtConverter implements DocumentConverter {
    @Override
    public void convert(String inputFile, String outputFile) {
        System.out.println("Converting " + inputFile + " to TXT as " + outputFile);
    }
}

```

**Factory**
```java
public abstract class DocumentConverterFactory {
    public abstract DocumentConverter createConverter();
}

public class PdfConverterFactory extends DocumentConverterFactory {
    @Override
    public DocumentConverter createConverter() {
        return new PdfConverter();
    }
}

public class DocxConverterFactory extends DocumentConverterFactory {
    @Override
    public DocumentConverter createConverter() {
        return new DocxConverter();
    }
}

public class TxtConverterFactory extends DocumentConverterFactory {
    @Override
    public DocumentConverter createConverter() {
        return new TxtConverter();
    }
}

```
**Client**
```java
public class DocumentService {
    public void exportDocument(DocumentConverterFactory factory, String inputFile, String outputFile) {
        DocumentConverter converter = factory.createConverter();
        converter.convert(inputFile, outputFile);
    }

    public static void main(String[] args) {
        DocumentService service = new DocumentService();
        service.exportDocument(new PdfConverterFactory(), "source.docx", "output.pdf");
        service.exportDocument(new DocxConverterFactory(), "source.pdf", "output.docx");
        service.exportDocument(new TxtConverterFactory(), "source.pdf", "output.txt");
    }
}
```
---

## 3.Report Generators

Let’s assume we have an analytics application allowing users to generate reports in different formats: Chart, Tabular, or Summary. Using the Factory Method pattern, we can instantiate the appropriate report generator based on the user’s selection

**Product**
```java
public interface ReportGenerator {
    void  generateReport(String data);
} 


public class ChartReportGenerator implements ReportGenerator{
    @Override 
    void generateReport(String data + + data){
        System.out.println( "generating chart report ...."): 
    }
}

public class TabularReportGenerator implements ReportGenerator{
    @Override 
    void generateReport(String data){
        System.out.println( "generating tabular report ...." + + data): 
    }
}

public class SummaryReportGenerator implements ReportGenerator{
    @Override 
    void generateReport(String data){
        System.out.println( "Generating Summary Report ...." + data ): 
    }
}
```

**Factory**
```java
public abstract class ReportGeneratorFactory{
    public abstract ReportGenerator createReportGenerator();
}

public class ChartGeneratorFactory extends ReportGeneratorFactory{
    public  ReportGenerator createReportGenerator(){
        return new  ChartReportGenerator();
    }
}

public class TabularGeneratorFactory extends ReportGeneratorFactory{
    public  ReportGenerator createReportGenerator(){
        return new TabularReportGenerator();
    }
}

public class SummaryGeneratorFactory extends ReportGeneratorFactory{
    public  ReportGenerator createReportGenerator(){
        return new SummaryReportGenerator();
    }
}

```
**Client**

```java
public class ReportingService{
    
    //CRUD

    //...
    
    public void createReport (ReportGeneratorFactory generatorFactory , String data){
        
        ReportGeneratorFactory generator = generatorFactory.createReportGenerator();
        generator.generateReport(data);
    }


    public static void main(String[] args) {
        ReportingService service = new ReportingService();
        service.createReport(new ChartReportGenerator()  , "data chart");
        service.createReport(new TabularReportGenerator(), "tabular data conent");
        service.createReport(new SummaryReportGenerator(), "summary data");
    }
}
```
---
## 4.Payment Gateway Integration


Assume you’re building an e-commerce application and want to support multiple payment methods, like Credit Card, PayPal, and Bitcoin. Using the Factory Method pattern, you can instantiate the appropriate payment gateway based on the user’s choice
**Product**

```java
public interface PaymentGateway {
    void  processPayment(BigDecimal amount);
} 


public class CreditCardGateway implements PaymentGateway{
    @Override 
    void processPayment(BigDecimal amount){
        System.out.println( "processing the creidt card with amount : " + amount): 
    }
}

public class PaypalGateway implements PaymentGateway{
    @Override 
    void processPayment(BigDecimal amount){
        System.out.println( "processing the paypal with amount : " + amount): 
    }
}

public class BitcoinGateway implements PaymentGateway{
    @Override 
    void processPayment(BigDecimal amount){
        System.out.println( "processing the Bit Coin with amount : " + amount ): 
    }
}
```

**Factory**
```java
public abstract class PaymentGatewayFactory{
    public abstract PaymentGateway createPaymentGateway();
}

public class CreditcardGatewayFactory extends PaymentGatewayFactory{
    public  PaymentGateway createPaymentGateway(){
        return new  CreditCardGateway();
    }
}

public class PaypalGatewayFactory extends PaymentGatewayFactory{
    public  PaymentGateway createPaymentGateway(){
        return new PaypalGateway();
    }
}

public class BitcoinGatewayFactory extends PaymentGatewayFactory{
    public  PaymentGateway createPaymentGateway(){
        return new BitcoinGateway();
    }
}

```
**Client**

```java
public class PaymentService{
    
    //CRUD

    //...
    
    public void checkout (PaymentGatewayFactory paymentFactory , BigDecimal amount){
        
        PaymentGateway gateway = paymentFactory.createPaymentGateway();
        gateway.processPayment(amount);
    }


    public static void main(String[] args) {
        PaymentService service = new PaymentService();
        service.checkout(new CreditcardGatewayFactory()  , "20.2");
        service.checkout(new PaypalGatewayFactory(), "30.0");
        service.checkout(new BitcoinGatewayFactory(), "40.9");
    }
}
```

---

## 5.Logistics Application

Assume we are building a logistics application where different modes of transport deliver goods. We want to calculate the delivery cost based on the transport mode (for simplicity, let’s consider Truck and Ship as transport modes). We will use the Factory Method pattern to create transport instances and calculate the delivery cost
**Product**

```java
public interface Transport {
    double  calculateDeliveryCost(int distance);
} 


public class Ship implements Transport{
    @Override 
    double calculateDeliveryCost(int distance){
        return distance * 1.00; 
    }
}

public class Truck implements Transport{
    @Override 
    double calculateDeliveryCost(int distance){
        return distance * 5.40;
    }
}


```

**Factory**
```java
public abstract class TransportFactory{
    public abstract Transport createTransport();
}

public class ShipFactory extends PaymentGatewayFactory{
    public  PaymentGateway createTransport(){
        return new  Ship();
    }
}

public class TruckFactory extends PaymentGatewayFactory{
    public  PaymentGateway createTransport(){
        return new Truck();
    }
}

```
**Client**

```java
public class LogisticsService{
    
    //CRUD

    //...
    
    public double getDeliveryCost (TransportFactory transportFactory , int distance){
        
        Transport transport = transportFactory.createTransport();
        return transport.calculateDeliveryCost(distance);
    }


    public static void main(String[] args) {
        LogisticsService service = new PaymentService();
        double shipDeliverCost = service.getDeliveryCost(new ShipFactory()  , "200");
        double truckDeliverCost = service.getDeliveryCost(new TruckFactory()  , "500");

        System.out.pringln("Ship delivery service : " + shipDeliverCost)
        System.out.pringln("Truck delivery service : " + truckDeliverCost)
    }
}
```

---
## ✅ Advantages

- Loose Coupling – separates object creation from usage.
- Adheres to SRP (Single Responsibility Principle).
- Supports OCP (Open/Closed Principle).
- Easy to extend with new product types.
- Facilitates testing via mocks/stubs.

## ❌ Disadvantages

- Can introduce unnecessary complexity.
- Overuse may lead to subclass proliferation.
- Object creation becomes indirect, reducing readability.
- Strong dependency on subclasses.