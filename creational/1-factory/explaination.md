# 🏭 Factory Design Pattern

**Category:** Creational  
**Intent:** Define an interface for creating objects, but let subclasses (or a factory) decide which class to instantiate.  
**Also Known As:** Simple Factory Pattern  

---

## 📖 What is the Factory Design Pattern?
According to *Gang of Four (GoF)*:

> A factory is an object used to create other objects.  
> It creates an object without exposing the creation logic to the client, and the client uses a common interface to access the newly created object.

In simple words:
- We have a **superclass** (or interface).
- Multiple **subclasses** implement it.
- Based on input data, the **Factory** decides which subclass to return.

---

## ⚡ Real-World Analogy
Think of a **car factory**:
- You place an order for a "SUV" or "Sedan".
- The factory decides *which exact model* to build.
- You only care about receiving the correct car, not *how* it was built.

---

## 📌 Problem Without Factory Pattern
Let’s say we build an app to display **Credit Card details**.  

We have 3 credit cards:
- `MoneyBack`
- `Titanium`
- `Platinum`

Each implements a `CreditCard` interface with methods:

````java
public interface CreditCard {
    String getCardType();
    int getCreditLimit();
    int getAnnualCharge();
}
````

### Product Implementations:

````java
public class MoneyBack implements CreditCard {
    public String getCardType() { return "MoneyBack"; }
    public int getCreditLimit() { return 15000; }
    public int getAnnualCharge() { return 500; }
}

public class Titanium implements CreditCard {
    public String getCardType() { return "Titanium Edge"; }
    public int getCreditLimit() { return 25000; }
    public int getAnnualCharge() { return 1500; }
}

public class Platinum implements CreditCard {
    public String getCardType() { return "Platinum Plus"; }
    public int getCreditLimit() { return 35000; }
    public int getAnnualCharge() { return 2000; }
}
````

### Client Without Factory:

````java
public class Main {
    public static void main(String[] args) {
        String cardType = "MoneyBack";
        CreditCard card = null;

        if (cardType.equals("MoneyBack")) {
            card = new MoneyBack();
        } else if (cardType.equals("Titanium")) {
            card = new Titanium();
        } else if (cardType.equals("Platinum")) {
            card = new Platinum();
        }

        if (card != null) {
            System.out.println("CardType: " + card.getCardType());
            System.out.println("CreditLimit: " + card.getCreditLimit());
            System.out.println("AnnualCharge: " + card.getAnnualCharge());
        } else {
            System.out.println("Invalid Card Type");
        }
    }
}
````

### ❌ Problems:

- Tight Coupling → Client code depends on concrete classes.
- Scalability Issue → Adding a new card requires modifying client code.
- Violation of Open/Closed Principle → Every new subclass forces changes to existing logic.
---

## ✅ Factory Pattern Implementation
We introduce a Factory Class that encapsulates the object creation logic.

### Factory Class:

````java
public class CreditCardFactory {
    public static CreditCard getCreditCard(String cardType) {
        if (cardType.equalsIgnoreCase("MoneyBack")) {
            return new MoneyBack();
        } else if (cardType.equalsIgnoreCase("Titanium")) {
            return new Titanium();
        } else if (cardType.equalsIgnoreCase("Platinum")) {
            return new Platinum();
        }
        return null;
    }
}
````

### Client With Factory:

````java
public class Main {
    public static void main(String[] args) {
        CreditCard card = CreditCardFactory.getCreditCard("Platinum");

        if (card != null) {
            System.out.println("CardType: " + card.getCardType());
            System.out.println("CreditLimit: " + card.getCreditLimit());
            System.out.println("AnnualCharge: " + card.getAnnualCharge());
        } else {
            System.out.println("Invalid Card Type");
        }
    }
}
````

### 📊 UML Diagram
![uml image](/creational/1-factory/uml.PNG)
---

🎯 When to Use Factory Pattern?
- When object creation is complex and should be centralized.
- When client code should not depend on concrete classes.
- When system needs to support new product types easily.
- When multiple related objects share a common interface.

---

⚠️ Limitations
- Still requires modification of factory code for new products (violates full Open/Closed Principle).
- Can lead to large factory classes if many product types exist.
👉 This limitation is solved by the Factory Method Pattern.
---

🔗 References
- Design Patterns: Elements of Reusable Object-Oriented Software (GoF Book)
- Adapted from: Factory Design Pattern in C# (converted to Java)