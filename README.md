# Pharmacy Management System (Java Multithreading)

A menu-driven Java console application (`Pharmacy.java`) demonstrating **Java multithreading**, **`synchronized` critical sections**, and **`LinkedList` + `Comparator` collections** for thread-safe medicine inventory management.

---

## Key Concepts & Features

- **`Medicine` Model:** Tracks medicine `name`, `price`, and `quantity`.
- **Thread-Safe `Pharmacy` Inventory (`synchronized`):**
  - `addMedicine`, `removeMedicine`, and `updateMedicine`
  - Sorted inventory views via `Comparator`: `displayByName()`, `displayByHighestPrice()`, and `displayByHighestQuantity()`
  - Concurrent-safe stock deduction in `sellMedicine()`
- **Multi-Threaded Purchases (`PMSystem extends Thread`):**
  - Spawns named customer threads (`Sonu`, `Monu`) running synchronized purchase transactions against the shared `Pharmacy` inventory.

---

## How to Compile & Run

Ensure **Java JDK (8+)** is installed:

```bash
javac Pharmacy.java
java PMSystem
```

Follow the interactive console menu (`1`–`6`) to display sorted inventory, run threaded medicine sales, or add/remove/update medicines.
