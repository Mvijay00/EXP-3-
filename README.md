# Aim:
To develop a smart contract that tracks the supply chain of luxury goods, ensuring authenticity.
# Algorithm:
The manufacturer records product creation details on-chain.


The product moves through different supply chain checkpoints.


The ownership of the product can be transferred securely.


Buyers can verify the product’s authenticity.

  NMAE : VIJAYARAGHAVAN M

  REG NO : 212225100058


# Program:
```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract LuxurySupplyChain {
    struct Product {
        string name;
        address currentOwner;
        bool verified;
    }

    mapping(uint256 => Product) public products;

    event ProductRegistered(uint256 productId, string name);
    event OwnershipTransferred(uint256 productId, address newOwner);

    function registerProduct(uint256 productId, string memory name) public {
        require(products[productId].currentOwner == address(0), "Product already registered");
        products[productId] = Product(name, msg.sender, true);
        emit ProductRegistered(productId, name);
    }

    function transferOwnership(uint256 productId, address newOwner) public {
        require(products[productId].currentOwner == msg.sender, "Not the owner");
        products[productId].currentOwner = newOwner;
        emit OwnershipTransferred(productId, newOwner);
    }

    function verifyProduct(uint256 productId) public view returns (string memory, address, bool) {
        Product memory p = products[productId];
        return (p.name, p.currentOwner, p.verified);
    }
}
```
# Expected Output:
A luxury good (e.g., a Rolex watch) is registered on-chain.


Ownership is transferred at every checkpoint.


Buyers can check the authenticity before purchasing.
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/57f39d63-cd89-4eb3-bf37-a547ed723a08" />
<img width="1917" height="921" alt="image" src="https://github.com/user-attachments/assets/35f544d1-12d0-41d5-af80-f62353ed0dd4" />
<img width="522" height="830" alt="image" src="https://github.com/user-attachments/assets/fee90a7d-eedb-43fe-b7d1-8b5c25dfe63a" />





# High-Level Overview:
Helps prevent counterfeit luxury goods.


Teaches real-world supply chain use cases.

# RESULT : 
The smart contract successfully tracks the supply chain of luxury goods, records ownership transfers, and enables buyers to verify product authenticity securely and transparently using blockchain technology.

