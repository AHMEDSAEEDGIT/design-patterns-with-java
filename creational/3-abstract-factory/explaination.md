# Abstract Factory Design Pattern (Creational)
### What is the Abstract Factory Design Pattern?

According to the **Gang of Four (GoF)** definition:

> The Abstract Factory Design Pattern provides a way to encapsulate a group of factories with a common theme without specifying their concrete classes.

- Abstract → hides implementation details.
- Factory → produces objects.
- Pattern → a reusable design solution.

In short, **Abstract Factory is a super factory (factory of factories)**.
It provides an interface for creating **families of related or dependent objects** without specifying their concrete implementations.

---
## Components

1. **AbstractFactory** → Declares operations for creating abstract products.
2. **ConcreteFactory** → Implements the operations to create concrete product objects.
3. **AbstractProduct** → Declares an interface for product objects.
4. **ConcreteProduct** → Implements the AbstractProduct interface.
5. **Client** → Uses AbstractFactory + AbstractProduct interfaces to create a family of product2.

## UML Diagram (Conceptual)

![](./imgs/abstract-factory-class-diagram.png)

---
## Abstract Factory Design Pattern (Vehicle Example)
### Step 1: Abstract Products
```java
// AbstractProductA
public interface IBike {
    void getDetails();
}


// AbstractProductB
public interface ICar {
    void getDetails();
}
```
### Step 2: Concrete Products
```java
// Concrete Product A1
public class RegularBike implements IBike {
    @Override
    public void getDetails() {
        System.out.println("Fetching RegularBike Details..");
    }
}

// Concrete Product A2
public class SportsBike implements IBike {
    @Override
    public void getDetails() {
        System.out.println("Fetching SportsBike Details..");
    }
}

// Concrete Product B1
public class RegularCar implements ICar {
    @Override
    public void getDetails() {
        System.out.println("Fetching RegularCar Details..");
    }
}

// Concrete Product B2
public class SportsCar implements ICar {
    @Override
    public void getDetails() {
        System.out.println("Fetching SportsCar Details..");
    }
}

```

### Step 3: Abstract Factory

```java
// Abstract Factory
public interface IVehicleFactory {
    IBike createBike();
    ICar createCar();
}
```


### Step 4: Concrete Factories
```java
// ConcreteFactory1 - Produces Regular family
public class RegularVehicleFactory implements IVehicleFactory {
    @Override
    public IBike createBike() {
        return new RegularBike();
    }

    @Override
    public ICar createCar() {
        return new RegularCar();
    }
}

// ConcreteFactory2 - Produces Sports family
public class SportsVehicleFactory implements IVehicleFactory {
    @Override
    public IBike createBike() {
        return new SportsBike();
    }

    @Override
    public ICar createCar() {
        return new SportsCar();
    }
}

Step 5: Client Code
public class AbstractFactoryDemo {
    public static void main(String[] args) {
        // Regular Vehicle Factory
        IVehicleFactory regularFactory = new RegularVehicleFactory();
        IBike regularBike = regularFactory.createBike();
        ICar regularCar = regularFactory.createCar();

        regularBike.getDetails();
        regularCar.getDetails();

        // Sports Vehicle Factory
        IVehicleFactory sportsFactory = new SportsVehicleFactory();
        IBike sportsBike = sportsFactory.createBike();
        ICar sportsCar = sportsFactory.createCar();

        sportsBike.getDetails();
        sportsCar.getDetails();
    }
}
```
### Output
```css
Fetching RegularBike Details..
Fetching RegularCar Details..
Fetching SportsBike Details..
Fetching SportsCar Details..
```

### UML Mapping
| Abstract Factory Pattern Component | Our Example                                            |
| ---------------------------------- | ------------------------------------------------------ |
| **AbstractFactory**                | `IVehicleFactory`                                      |
| **ConcreteFactory**                | `RegularVehicleFactory`, `SportsVehicleFactory`        |
| **AbstractProduct**                | `IBike`, `ICar`                                        |
| **ConcreteProduct**                | `RegularBike`, `SportsBike`, `RegularCar`, `SportsCar` |
| **Client**                         | `AbstractFactoryDemo (main)`                           |

---


## 🔗 More Examples of Abstract Factory

- [Furniture Shop](examples/abstract-factory/furniture-shop.md)  
- [Payment Gateways in E-commerce](examples/abstract-factory/payment-gateways.md)  
- [Vehicle Manufacturing Company](examples/abstract-factory/vehicle-manufacturing.md)  
- [Cross-Platform UI Development](examples/abstract-factory/cross-platform-ui.md)  
- [Managing Connections to Different Types of Databases](examples/abstract-factory/database-connections.md)  


---
## Differences Between Abstract Factory and Factory Method

Both **Abstract Factory** and **Factory Method** are creational design patterns that promote loose coupling by abstracting object creation. However, they serve different purposes and are applied in **different contexts**.

### 1. Key Differences

| Aspect                   | Abstract Factory                                                                                              | Factory Method                                                                                                 |
| ------------------------ | ------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| **Level of Abstraction** | Provides an **interface for creating families of related objects** without specifying their concrete classes. | Defines a **method in a class** that creates an object; subclasses decide which concrete class to instantiate. |
| **Purpose**              | Used when a system needs to create **multiple families of related products** (factory of factories).          | Used when a **single product** has multiple implementations and the exact one should be chosen at runtime.     |
| **Complexity**           | More complex — handles **multiple product types** that are often designed to work together as a family.       | Simpler — focuses on **creating one product type** at a time.                                                  |
| **Client Knowledge**     | Client only sees **interfaces of products**, never the concrete implementations.                              | Client is decoupled from the concrete instantiation but tied to a **single product hierarchy**.                |
| **Flexibility**          | Easy to swap entire families of products.                                                                     | Easy to introduce new product variants by subclassing.                                                         |

### 2. When to Use
#### ✅ Abstract Factory

- When your system needs to create multiple related objects designed to work together.
- When you want to provide a library of products without exposing implementation details.
- When you need to enforce consistency among products (e.g., all UI elements following a theme).

#### ✅ Factory Method

- When you need a method to create objects but the exact type isn’t known until runtime.
- When you want to give subclasses the responsibility for deciding which object to create.
- When you want to encapsulate object creation logic in one place.

| Aspect          | Factory Method                       | Abstract Factory                             |
| --------------- | ------------------------------------ | -------------------------------------------- |
| **Purpose**     | Creates **one** product.             | Creates **families** of products.            |
| **Complexity**  | Simpler.                             | More complex (factories of factories).       |
| **Scalability** | Limited to single product hierarchy. | Can easily extend multiple product families. |

