# Senior-Level Coding Patterns

***The biggest differences are rarely clever syntax. They are the boundaries, constraints, failure paths, and assumptions the code makes difficult to ignore.***

### The interesting part is not how clever the code looks. It is how many reasonable future mistakes the structure makes difficult to create.

That pattern appears in several different forms.

## 1. Invalid States Are Harder to Represent

Consider this perfectly reasonable type:

```ts
type Order = {
  isPaid: boolean;
  isCancelled: boolean;
  isRefunded: boolean;
};
```

Each property is easy to understand. The problem only appears when those values begin combining independently.

```text
isPaid = false
isCancelled = true
isRefunded = true
```

What does that state mean?

- Can an unpaid order be refunded? 
- Can an unpaid order be cancelled? 
- Can something be cancelled and refunded simultaneously? 
- Does cancellation describe the current state of the order or merely an event that happened earlier?

You can solve these problems with ***validation***, but validation means the application can first construct a meaningless state and must then remember to reject it.

A stronger model may represent the actual lifecycle:

```ts
type OrderStatus =
  | 'pending'
  | 'paid'
  | 'cancelled'
  | 'refunded';
```

Even this may not be sufficient in a complicated domain. If transitions carry business rules, explicit operations such as `refundPaidOrder()` or `cancelPendingOrder()` may express the system more accurately than arbitrary assignment to a status field.

The important principle is not “use enums instead of booleans.” ***It is to move important invariants closer to the structure of the software.***

***Validation*** catches bad states after code attempts to create them. ***Better modeling*** reduces how easily those states can exist at all.

Sometimes the protection belongs in a type system. Sometimes it belongs in database constraints, domain functions, constructors, transition APIs, or exhaustive handling. The implementation varies, but the underlying goal stays the same: **do not depend entirely on every future caller remembering every business rule.**

## 2. Ownership Is Narrower Than Accessibility

A value often becomes shared for legitimate reasons. It begins in one module. Another part of the application needs it, so it becomes accessible there too. Later another consumer appears. Eventually there is one convenient shared place from which many parts of the system can read the same information.

***The architectural mistake happens when broad accessibility quietly turns into broad ownership.***

Suppose several parts of an application need to know whether an account is suspended. Billing may display that status. Authorization checks may depend on it. An administrative UI may show it. Background processing might alter its behavior when suspension is active. There is nothing inherently problematic about all those consumers being able to read the state. That does not mean all of them should be allowed to decide it.

A design may expose:

```ts
account.isSuspended()
```

widely while keeping:

```ts
suspendAccount(...)
```

behind a much narrower domain boundary.

This becomes more important as systems grow. When several modules can independently update the same concept, business rules start to fragment. One code path applies the correct validation. Another forgets an audit event. A third updates local state without executing the actual domain transition.

Eventually debugging becomes difficult because nobody can answer a simple question confidently: which part of the system actually owns this decision?

This pattern appears in frontend state, caches, configuration, permissions, workflow state, feature flags, and domain entities.

***Many places may need information. Far fewer places should usually have authority over what that information means.***

## 3. Important Side Effects Are Difficult to Miss

Some deceptively clean code can hide very different operational consequences:

```ts
await saveOrder(order);
await chargeCustomer(order);
await publishOrderCreated(order);
```

The three lines look structurally similar. Their failure semantics may be completely different.

The first operation might participate in a local database transaction. The second crosses the network to a payment provider that cannot be rolled back with your database. The third may publish a message that another system can consume immediately. If every step succeeds, the sequence looks simple. Its real architecture appears when one step fails halfway through.

Suppose the database update succeeds and the charge succeeds, but event publication fails. 
- Can the operation safely be retried? 
- Could retrying charge the customer twice? 
- Which system now contains the authoritative record of what happened?

This is why seemingly innocent helpers can become dangerous when they conceal important effects:

```ts
await completeOrder(order);
```

If that function secretly updates the database, charges a customer, emits an event, and sends an email, the caller loses visibility into which actions are atomic, reversible, repeatable, or externally observable. ***Strong production code often makes consequential side effects visible through structure.***

That does not mean every external call requires layers of ceremony. ***It means that when an operation changes recovery semantics, the code should make that boundary difficult to overlook.***

Once money moves, a message leaves the process, or another system accepts a request, failure is no longer purely local. The code becomes easier to reason about when those transitions remain visible.

## 4. Duplication Is Sometimes Left Alone

Repeated code naturally attracts refactoring.

Two blocks look similar, so combining them seems cleaner.

Sometimes that is exactly the right choice. In other cases, duplication contains useful information: the system does not yet know whether two concepts truly belong together.

Imagine trial cancellation and paid-subscription cancellation.

At first, both might perform almost identical steps. A shared abstraction therefore looks obvious.

Then paid subscriptions acquire refund rules. Trials receive retention behavior. One cancellation preserves access until the end of a billing period while another terminates access immediately. Regulatory behavior may eventually apply to only one of them.

The once-simple abstraction begins collecting options:

```ts
cancelSubscription({
  refund: true,
  retainAccess: false,
  immediate: false,
  ...
});
```

At that point, the abstraction is no longer expressing one concept. It is coordinating several concepts that happened to share syntax earlier in their lifecycle.

This is why similarity should be treated as evidence worth investigating rather than automatic proof of a shared abstraction.

Sometimes allowing duplication temporarily preserves independence until repeated changes reveal a stable common boundary.

When that boundary becomes clear, abstraction becomes easier to justify. Until then, a little duplication may be cheaper than coupling concepts whose futures are still uncertain.

[← Back: The Coding Loop](<../>)
