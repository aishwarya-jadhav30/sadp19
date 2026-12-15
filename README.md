# Slip 19 — Pizza Store (Factory Method Pattern)

## Question
Write a Java Program to implement Factory method for Pizza Store with `createPizza()`, `orederPizza()`, `prepare()`, `Bake()`, `cut()`, `box()`. Use this to create variety of pizza’s like `NyStyleCheesePizza`, `ChicagoStyleCheesePizza` etc.

*(Note: Same practical problem as Slip 04.)*

## Assumptions
- Preserved the exact method spellings from the exam slip: `orederPizza()` and `Bake()`.

## Design Pattern Used
- **Pattern Name:** Factory Method Pattern (Creational)
- **Intent:** Let subclasses (`NYPizzaStore`, `ChicagoPizzaStore`) decide which `Pizza` object to instantiate inside `createPizza()`.
- **Why this pattern:** Keeps ordering steps standardized in `PizzaStore.orederPizza()` while allowing regional pizza variations.

## Participants
- **Creator:** `PizzaStore` (in `PizzaTestDrive.java`)
- **Concrete Creators:** `NYPizzaStore`, `ChicagoPizzaStore`
- **Product:** `Pizza` (in `PizzaTestDrive.java`)
- **Concrete Products:** `NyStyleCheesePizza`, `NyStyleVeggiePizza`, `ChicagoStyleCheesePizza`, `ChicagoStyleVeggiePizza`
- **Client:** `PizzaTestDrive` (`PizzaTestDrive.java`)

## UML Class Diagram
```mermaid
classDiagram
    class PizzaStore {
        <<abstract>>
        +orederPizza(String type) Pizza
        #createPizza(String type)* Pizza
    }
    class NYPizzaStore
    class ChicagoPizzaStore
    class Pizza {
        <<abstract>>
        +prepare()
        +Bake()
        +cut()
        +box()
    }
    PizzaStore <|-- NYPizzaStore
    PizzaStore <|-- ChicagoPizzaStore
    Pizza <|-- NyStyleCheesePizza
    Pizza <|-- ChicagoStyleCheesePizza
```

## How to Run
```bash
cd PracticalSlips/SADP_Java/Slip19
javac PizzaTestDrive.java
java PizzaTestDrive
```

## Verified Output
```text
--- Ordering NY Cheese Pizza ---
Preparing NY Style Sauce and Cheese Pizza
Tossing dough: Thin Crust Dough
Adding sauce: Marinara Sauce
Adding toppings: Grated Reggiano Cheese
Bake for 25 minutes at 350
Cutting the pizza into diagonal slices
Place pizza in official PizzaStore box
Ethan ordered a NY Style Sauce and Cheese Pizza

--- Ordering Chicago Cheese Pizza ---
Preparing Chicago Style Deep Dish Cheese Pizza
Tossing dough: Extra Thick Crust Dough
Adding sauce: Plum Tomato Sauce
Adding toppings: Shredded Mozzarella Cheese
Bake for 25 minutes at 350
Cutting the pizza into square slices
Place pizza in official PizzaStore box
Joel ordered a Chicago Style Deep Dish Cheese Pizza

--- Ordering NY Veggie Pizza ---
Preparing NY Style Veggie Pizza
Tossing dough: Thin Crust Dough
Adding sauce: Marinara Sauce
Adding toppings: Mushrooms, Onions, Red Peppers
Bake for 25 minutes at 350
Cutting the pizza into diagonal slices
Place pizza in official PizzaStore box
Maya ordered a NY Style Veggie Pizza
```

## Viva Questions & Answers
1. **Why is `createPizza()` declared `abstract` in `PizzaStore`?**
   So each regional store subclass is forced to provide its own pizza instantiation logic.
2. **How does `ChicagoStyleCheesePizza` customize cutting?**
   It overrides `cut()` to cut the deep-dish pizza into square slices instead of diagonal slices.
3. **What problem does Factory Method solve?**
   It eliminates tight coupling between creator code and concrete `new` instantiations.
4. **How would you add a CaliforniaPizzaStore?**
   Extend `PizzaStore` in a new `CaliforniaPizzaStore` class and implement `createPizza()` without altering existing stores.
