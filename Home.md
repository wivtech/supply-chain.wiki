# WiVTech Supply Chain

Welcome to the WiVTech Supply Chain wiki!

This project is a blockchain-based supply chain application build with Substrate.
The goal is to provide people with capability to track and trace unique assets: where they originated and what path they made.

Our application consists of two parts: blockchain node (based on Substrate framework) and web application.

## Blockchain node

This piece of Software can be used per se (with our or with alternative UI): by installing it in closed network or, potentially, by integrating it as "parachain" into Polkadot. Being based on Substrate, the Node component inherits all benefits of it, including possibility of fork-less upgrade. In case of becoming a parachain, the node will also gain all security benefits of Polkadot's "relay chain".

Back-end application logic is implemented as a "pallet" and not as a smart-contract &mdash; pallets are better integrated with Substrate, statically compiled, have the lowest performance overhead and, in general, are more secure. Even given that there exist ERC-721 token implementations for Substrate, smart contracts seems to be a sub-optimal solution with complicated initialization, overflexibility and poor performance comparing to Substrate runtime modules a.k.a. pallets.

## Web application

Application itself is a NodeJS server connected to the blockchain node, MySQL database and IPFS node. By connecting to the server over HTTPS a user can interact with the blockchain node over convenient web-based user interface. IPFS node is used for storing miscellaneous non-critical resources. Since, all data putted on-chain is replicated to all connected nodes, such resources would clutter on-chain space. That's why we store them in IPFS and record their hashes on-chain in order to be able verify them afterwards. Important data like users, their roles and assets themselves is stored on-chain.

# M1

For the first milestone, we have implemented the following features.

Users management:
* sign-up procedure: choice of handle, password and "buyer" or "supplier" role
* seed phrases which can be generated automatically or chosen manually in case of account recovery
* sign-in by password

Assets management:
* creation of unique assets, which have a serial number, description and some image attached
* assets approval by users with Admin role
* assets transfer between users

## Quick Start

One limitation of current implementation is that in order to submit any transaction, a user has to sign-up as one of "well-known" accounts.