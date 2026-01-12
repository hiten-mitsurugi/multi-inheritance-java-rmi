# RMI Online Shop - Multi-Level Inheritance Demo

A distributed Java application demonstrating **Java RMI (Remote Method Invocation)** with **Multi-Level Inheritance** through an online shopping system.

## 📋 Overview

This project implements a client-server architecture using Java RMI, featuring:
- **Multi-level inheritance**: `GenProduct` → `Product` → `Warranty`
- Remote shopping cart management
- Product catalog loaded from XML
- Admin and customer interfaces

## 🏗️ Architecture

### Inheritance Hierarchy
```
ProductInterface (Remote Interface)
    ↓
GenProduct (Base Implementation)
    ↓
Product (Intermediate Class)
    ↓
Warranty (Extended with warranty information)
```

### Components

#### Server Side (`/server`)
- **Server.java** - Main server that creates RMI registry and binds remote objects
- **GenProduct.java** - Base product class implementing ProductInterface
- **Product.java** - Intermediate class extending GenProduct
- **Warranty.java** - Final class adding warranty information
- **Cart.java** - Shopping cart implementation
- **ProductInterface.java** - Remote interface for product operations
- **CartInterface.java** - Remote interface for cart operations
- **product.xml** - Product catalog data

#### Client Side (`/client`)
- **Client.java** - Client application with admin and customer modes
- **ProductInterface.java** - Remote interface (client copy)
- **CartInterface.java** - Remote interface (client copy)

## ✨ Features

### Admin Mode
- View all products with details
- View cart summary (all customer purchases)

### Customer Mode
- View shopping cart
- Add products to cart
- View available products with real-time inventory

### Product Management
- Products loaded dynamically from XML
- Real-time quantity updates
- Price management (retail and store price)
- Warranty information tracking

## 🚀 Getting Started

### Prerequisites
- Java Development Kit (JDK) 8 or higher
- Basic understanding of Java RMI

### Installation & Running

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd RMI-Multi-Level\ Inheritance
   ```

2. **Compile Server Files**
   ```bash
   cd server
   javac *.java
   ```

3. **Compile Client Files**
   ```bash
   cd ../client
   javac *.java
   ```

4. **Start the Server**
   ```bash
   cd ../server
   java Server
   ```
   
   Expected output:
   ```
   Server has been started...
   Product added to server: [product details]
   Exporting and binding of Objects has been completed...
   ```

5. **Run the Client** (in a new terminal)
   ```bash
   cd client
   java Client
   ```

## 🎮 Usage

### Client Interface
When you run the client, you'll be prompted to choose user type:

**As Admin:**
```
[1] View Products
[2] View Summary
[3] Exit
```

**As Customer:**
```
[1] View Cart
[2] Add to Cart
[3] Exit
```

### Sample Workflow
1. Run client as "customer"
2. Select option [2] to add products
3. Choose a product by number
4. Enter desired quantity
5. View cart with option [1]

## 📦 Product Data Structure

Products are defined in `product.xml`:
```xml
<product>
    <code>123</code>
    <name>Laptop</name>
    <description>Lenovo Laptop</description>
    <manufacturer>Lenovo</manufacturer>
    <storePrice>21740.90</storePrice>
    <retailPrice>31740.91</retailPrice>
    <quantity>100</quantity>
    <warranty>2 years</warranty>
</product>
```

## 🔧 Configuration

- **RMI Registry Port**: 9100
- **Server Host**: 127.0.0.1 (localhost)
- **Max Cart Items**: 10

To change the port or host, modify:
- Server.java: `LocateRegistry.createRegistry(9100)`
- Client.java: `LocateRegistry.getRegistry("127.0.0.1", 9100)`

## 🎓 Learning Objectives

This project demonstrates:
1. **Java RMI Fundamentals**
   - Remote interface definition
   - Object export and binding
   - Registry management
   - Remote method invocation

2. **Multi-Level Inheritance**
   - Three-tier inheritance structure
   - Method overriding across levels
   - Interface implementation in base class

3. **Distributed Systems**
   - Client-server communication
   - Remote object management
   - Shared state handling

4. **XML Integration**
   - XML parsing with DOM
   - Dynamic object creation from data

## 📝 Key Concepts

### Remote Method Invocation (RMI)
RMI allows Java objects on different JVMs to communicate as if they were local objects.

### Multi-Level Inheritance Benefits
- **GenProduct**: Core product attributes and behavior
- **Product**: Intermediate extension point
- **Warranty**: Additional warranty-specific functionality

### Remote Object Export
```java
ProductInterface stub = (ProductInterface) UnicastRemoteObject.exportObject(product, 0);
registry.rebind(product.getName(), stub);
```

## 🐛 Troubleshooting

**Server Error: "Port already in use"**
- Change the port number in both Server.java and Client.java

**Client Error: "Connection refused"**
- Ensure the server is running before starting the client
- Check firewall settings for port 9100

**Remote Exception**
- Verify network connectivity
- Check that server hostname is correctly set

## 📚 Project Structure
```
RMI-Multi-Level Inheritance/
├── client/
│   ├── CartInterface.java
│   ├── Client.java
│   └── ProductInterface.java
├── server/
│   ├── Cart.java
│   ├── CartInterface.java
│   ├── GenProduct.java
│   ├── Product.java
│   ├── ProductInterface.java
│   ├── Server.java
│   ├── Warranty.java
│   └── product.xml
└── README.md
```

## 🤝 Contributing

Feel free to fork this project and submit pull requests for improvements!

## 📄 License

This project is created for educational purposes as part of IT106 coursework.

## 👥 Author

**Course**: IT106 - 2nd Year, 2nd Semester

---

**Note**: This is a demonstration project for learning Java RMI and object-oriented programming concepts.
