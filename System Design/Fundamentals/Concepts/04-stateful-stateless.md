# Stateful and Stateless Systems

These notes cover the topic independently. System Design Academy lists the full lesson as locked. [Foundation course catalog](https://www.systemdesign.academy/courses/foundation), [Stateless vs Stateful Systems lesson](https://www.systemdesign.academy/courses/foundation/lessons/core-fundamentals/stateless-vs-stateful)

## What makes a component stateful?

**State** is information retained from one operation that can affect a later one. A shopping cart, a login session, and the current position in a multiplayer game are examples.

- A **stateful component** retains information that it needs for later operations. For example, an application server might keep a shopper’s cart in its own memory and use it when the shopper returns.
- A **stateless application instance** can handle a request using the request itself and any shared dependencies. For example, any API instance can handle `GET /products/42` by reading product 42 from the same catalog database.

Name the layer when describing a design. An API tier can be stateless even when the application stores durable business data in a database. A local cache is also compatible with a stateless tier if another instance can rebuild the cache and still serve requests correctly. [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel05-bp06.html)

**HTTP is a stateless protocol.** Each request has its own meaning, even when requests reuse a connection. A web application can maintain a session over HTTP by sending a session ID in each request and using that ID to retrieve stored context. See [Session Management](03-session-managment.md) for the authentication flow. [RFC 9110, Section 3.3](https://www.rfc-editor.org/rfc/rfc9110.html#section-3.3)

## Example with two application servers

### Cart stored in server memory

1. A shopper adds an item, and the load balancer sends the request to server A.
2. Server A stores the cart in its own memory.
3. The shopper opens the cart, and the load balancer sends the request to server B. Server B has no record of the cart.

**Session affinity**, also called **sticky sessions**, routes the shopper’s subsequent requests to server A while the affinity holds. Traffic can become uneven across servers, and the shopper loses the cart if server A fails and the only copy was in memory. [System Design Academy on sticky sessions](https://www.systemdesign.academy/glossary/sticky-session)

### Cart stored in a shared data store

Store the cart in a shared database or key-value store and include a cart identifier in each request. Server A can save the cart and server B can read it. Either server can be replaced without losing the saved cart, provided the shared store retains the data and remains available.

```mermaid
flowchart LR
    C[Shopper] --> LB[Load balancer]
    LB --> A[API server A]
    LB --> B[API server B]
    A --> S[(Shared cart store)]
    B --> S
```

The API instances are now stateless with respect to the cart. The shared store owns the cart state, and its latency, capacity, and availability affect requests that access it. [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel05-bp06.html)

## Design trade-offs

| Consideration | Stateless application instances | Instances with required local state |
| --- | --- | --- |
| Routing | Any healthy instance with access to the necessary dependencies can serve a request. | Requests go to the instance that owns the state or to one that has a usable copy. |
| Scaling | Add or remove application instances independently of stored data. Shared dependencies can still limit throughput. | Adding instances may require partitioning state or redistributing ownership. |
| Failure and deployment | Replacing an instance preserves data held elsewhere. In-flight requests or open connections can still be interrupted. | Recovery depends on whether the state can be reloaded, replicated, or reconstructed. |
| Latency | Reading external state can add a network round trip. | Local state can avoid a remote lookup, with extra work if instances must coordinate or replicate changes. |

### Choosing where state lives

- **In the request.** Use this when the client can supply the needed context each time. A unit-conversion endpoint needs only the value and units.
- **In a shared store.** Use this when several instances need the same mutable state. Store orders in a durable database, and choose a session store whose lifetime and availability match the application’s needs.
- **With the instance handling the work.** Use this when the state belongs to a live connection or an instance owns a workload, such as an active multiplayer match. If users must resume after a failure, save or replicate the state needed for recovery.

When reasoning about a design, pick a request and identify which earlier information it needs, where that information lives, and what happens if the instance holding it disappears.
