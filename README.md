LRU Cache Implementation (Java)
📖 Description

A simple and efficient Least Recently Used (LRU) Cache implementation in Java using LinkedHashMap.
The cache automatically removes the least recently accessed entry when the capacity is exceeded.

🚀 Features

Implements custom LruCache interface

Uses LinkedHashMap with access-order for LRU behavior

Supports get(), put(), and dynamic setCapacity() methods

🧠 Concepts Used

Object-Oriented Programming (Interfaces, Inheritance, Overriding)

Java Collections Framework

Caching and Memory Optimization

▶️ Example Usage
LruCache cache = new DefaultLruCache();
cache.setCapacity(3);
cache.put(1, 10);
cache.put(2, 20);
cache.put(3, 30);
System.out.println(cache.get(2)); // 20
cache.put(4, 40); // Evicts key 1 (Least Recently Used)
