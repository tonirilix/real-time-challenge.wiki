## Demo
![alt text](https://ucc3f1edf514b821895376dbf29a.previews.dropboxusercontent.com/p/orig/AAVrfXfOqlMKFskZk75AC-gGJ_0yh-TKlP-PuEi0x54cj0rq1RJaND7Z_bLOhHpNPm9Xk5a5iHRJxsonq8yjeplIshDHYNoyuxP-0TM3aQCLCMmTVsI9J9cHBMmZqvHcvNbZTlGlrbzTcZMd25PmZUlZkDDweeEfrMWvzyEH_lTNdT3-t4nqjad8yfyGdrtFmit2VsgD11s4ggXaFI1yyD82vJDHGx5PKpe9CXot0P0m-vSjLPKsST45MmbS9zVHXH7_kEyUmWLzYxY1xKqdHIoO6GHMUCDphqSuDR_v_hZwfepkG3-dguYgrPMUshYNHXc/p.gif?size_mode=5 "Demo")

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

![alt text](https://uc71e08d10d905a023831bd43f2a.previews.dropboxusercontent.com/p/thumb/AAXjfg8XDgwsxti4YfL4wNFjmqgXf4wroP7OP5Gml6HsTu2kO58iuF3Jc90iihuWNGndVm_gjGbWoVpOCtgHMYheLnVwKfzSsD_zVcGBgkDNBj_WWyHo4rN-5IYT0fkARSkWp94TiaIWOr_BbRfJLlrk55oqGJBozD3LGDMf10VkxfIJwFr87Ty_C0IhFkx7k2shAffnZbxxHbVVmEgtHfNmkyJV3IzlD-4W8iGC5vZHoALN3niH7Unl5qoYxKt9sXgKQ38Il97C59dEcWErjo96/p.png?size_mode=5
 "Client Structure")


## Client async structure
![alt text](https://ucb099b5cd3274561216079c8603.previews.dropboxusercontent.com/p/thumb/AAUXEduRYfn5feUEOa-7WLUAyYLMfvUv4QAED6x-kqst3ZA4oif6ojZNwqZvldCbFnhB8foDNmR1yNW7Jddih0Xz-8bcSSWzNeAQpSui1djwusyJnPTE2bSLPuYsHkKMjvNTdh9TD7Gng26fhib1FLnyI8CIjRvXGb0iiUICQbQ3Aeje5Bl3DWediNrt1Gt240xVQL0F9BLBrMGboo6W6Imztf5oIHTcvtxE8jdllYZpHf2Dh-ZLQOtf7HDXxryBFSSubgOxkMDvexoqojgOALEW/p.png?size_mode=5 "Client Structure")

## Server structure proposal

This structure is very simple but helps to solve the current problem in a future prove way.
- Cluster of lambdas
- Cluster of RethinkDB instances
- A utilities subnetwork. 
- Authentication through jwt

![alt text](https://ucdbbb6c057991d70a7446228721.previews.dropboxusercontent.com/p/thumb/AAV1VEc5mL3urRZPZ0Z3XYlpbvRPG-XjlmOT4AvONnaG_7SzqxcBq3mYKqYNtrZffMQDuzJGclFtXaa5sLSO3nZpSIPajsBa1scDFmP1Y04aHraiECx4tsgGtG-tly7cDDtZZ91KEB68lzbwWlERxZHElHhyDTf4hLDpBAaGImDm081Lksyw1pfW5mpcPR6vYimmvfoOo9IeWiRxbp1eHkxHgMa60f5y1nr00Ji2OaAQQKwW9ji-yf84RlGVvrgqhvT3zhzKCgfQ2zY29sRGtxai/p.png?size_mode=5 "Client Structure")

## Server functional focus
Since the server code will be stored in lambdas it was easier to approach a more funcional programming structure to keep it simple as the requirements grow.
