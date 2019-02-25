## Demo
![Demo animation](https://lh3.googleusercontent.com/f5B_AXlG9n6OskMs36esDWxosk67LxAa3rd3Y9tHA3ZNctw16tHe8-mdVkyQGGs_f1Uc2cuSSw4Uyw=w2880-h1440-rw "Demo")

## Tech choices
* **AWS Lambda**: Fault-tolerant application and continuos scaling is required. A microservice is useful when small methods need to be executed and they don't depend on the whole server to work.
* **Deepstream**: Lightning fast server that provides data-sync, pub-sub and request-response as well as all the security, failover, loadbalancing and encryption features necessary for scalable production realtime apps.
* **RethinkDb**: RethinkDB is the open-source, scalable database that makes building realtime apps dramatically easier.
* **NodeJS/Typescript**: All the glory of node with Typescript helps to better handle typo errors. It's helpful for big teams.
* **RxJS**: Reactive programming is helpful to orchestrate plenty of async operations over which some manipulation could be needed.

## Communication Layer
In order to fulfill the requirements, this application needs at least two communication protocols: HTTP, WebSocket. Thus is needed to create a client structure to properly handle both protocols seamlessly. 
RxJS is a perfect match to manipulate async data regardless of the source. We can multiplex data streams over a single communication channel.

## Modular client structure
A facade is needed for an easy access to a large body of code. Let the Senior developer worry about the bigger structure and don't let Junior developers be less productive.
Async services are responsible to communicate with external sources through actions that will be executed by the specific gateway. Custom async services will be injected as needed, that way we only depend on abstractions. 

In the image bellow, the squares in gray are elements that still need to be created for this demo: 
- Command patter
- @ngrx implementation for a more predictable state management.

![Modular client structure](https://lh5.googleusercontent.com/xyFj5-IjLPrqwLCHQJv8Eh8to3k1pL9WbnmnLVP2QqREpEiAjVeh2fuwTpkjgSThMHUh-FA1JJXdGw=w2880-h1440
 "Client Structure")


## Client async structure
![Client async structure](https://lh4.googleusercontent.com/33oPJ3F16Fh5-f6OKFoYH4pJZ47BHJIWG4jODJ1_6wC6YQi8nV_m6TovxvU1I8Biz1S6c1KDVQompg=w2880-h1440-rw "Client async structure")

## Server structure proposal

This structure is very simple but helps to solve the current problem in a future prove way.
- Cluster of lambdas
- Cluster of RethinkDB instances
- A utilities subnetwork. 
- Authentication through jwt

![Server structure proposal](https://lh4.googleusercontent.com/p5tgw9OGF22lO5xHl96m877jxt4zSQMh3yq6XbiNLz_jEhHt213MfonwRKlBT1C1KypIxnB4geKZNw=w2880-h1440 "Server structure proposal")

## Server functional focus
Since the server code will be stored in lambdas it was easier to approach a more funcional programming structure to keep it simple as the requirements grow.
