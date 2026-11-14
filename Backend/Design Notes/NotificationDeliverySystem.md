# Notification Delivery System

Design an in-process notification system that:

Supports Email, SMS, Push.
Caller chooses the channel.
New channels should be easy to add.
Unsupported channels should return an error.
Delivery failures should be reported.
Initially, no retries/fallbacks are required.

                         ┌──────────────────────────┐
                         │   NotificationService    │
                         ├──────────────────────────┤
                         │ + send(notification)     │
                         │ + send(notification,     │
                         │       channelType)       │
                         └────────────┬─────────────┘
                                      │
                         ┌────────────┴─────────────┐
                         │                          │
                         ▼                          ▼
              ┌──────────────────┐      ┌──────────────────────┐
              │  ChannelSelector │      │ NotificationRegistry │
              ├──────────────────┤      ├──────────────────────┤
              │ + select(...)    │      │ + get(type)          │
              └────────┬─────────┘      │ + register(...)       │
                       │                └──────────┬───────────┘
                       │                           │
                       ▼                           ▼
             ┌──────────────────────┐    ┌─────────────────────┐
             │ ChannelSelectionPolicy│    │ NotificationChannel │
             ├──────────────────────┤    │    <<interface>>    │
             │ + select(...)        │    ├─────────────────────┤
             └──────────┬───────────┘    │ + send(...)          │
                        │                └──────────┬──────────┘
               ┌────────┼─────────┐                │
               ▼        ▼         ▼                │
          Payment    Marketing   Alert             │
          Policy     Policy      Policy            │
                                                   │
                                  ┌────────────────┼──────────────┐
                                  ▼                ▼              ▼
                            ┌───────────┐    ┌───────────┐   ┌───────────┐
                            │SmsChannel │    │EmailChannel│   │PushChannel│
                            └─────┬─────┘    └─────┬─────┘   └─────┬─────┘
                                  │                │               │
                                  ▼                ▼               ▼
                            SmsProvider      EmailProvider    PushProvider

# Notification Delivery System — LLD Revision Notes

## 1. Initial Requirements

Build an in-process notification system supporting:

* SMS
* Email
* Push

Requirements:

* Caller may explicitly choose a channel.
* New channels should be easy to add.
* Notification delivery logic should not be inside the caller/business code.
* Unsupported/unregistered channels should produce a clear error.
* Delivery failures should be reported.
* No retry/fallback initially.
* Channels/providers are configured at application startup.

---

# 2. Start With the Core Question

Don't start with:

> "Which design pattern should I use?"

Start with:

1. What varies?
2. What should remain stable?
3. Who owns the variation?
4. How can I make that variation replaceable?

For this system:

```text
What varies?
    ↓
How a notification is delivered
    ↓
Email / SMS / Push
    ↓
Encapsulate behind NotificationChannel
```

---

# 3. Core Abstraction

```java
interface NotificationChannel {
    DeliveryResult send(Notification notification);
}
```

Implementations:

```text
NotificationChannel
       ├── SmsChannel
       ├── EmailChannel
       └── PushChannel
```

The `NotificationService` should not know how SMS, Email, or Push delivery actually works.

---

# 4. NotificationService Responsibility

The service is primarily an **orchestrator**.

For explicit channel selection:

```java
DeliveryResult send(Notification notification, ChannelType type) {
    NotificationChannel channel = registry.get(type);

    if (channel == null) {
        throw new ChannelNotRegisteredException(type);
    }

    return channel.send(notification);
}
```

It should NOT contain:

* SMS payload construction
* phone-number validation
* email payload construction
* APNs/FCM logic
* Twilio-specific code
* provider-specific logic

Think:

> `NotificationService` coordinates; `NotificationChannel` delivers.

---

# 5. NotificationChannel Responsibility

Each channel owns channel-specific behavior.

For SMS:

```text
SmsChannel
    ↓
validate notification
    ↓
extract SMS-relevant data
    ↓
create SmsPayload
    ↓
SmsProvider.send(payload)
```

Example:

```java
class SmsChannel implements NotificationChannel {

    private final SmsProvider provider;

    public DeliveryResult send(Notification notification) {
        validate(notification);

        SmsPayload payload = createPayload(notification);

        return provider.send(payload);
    }
}
```

Email and Push follow the same conceptual structure.

---

# 6. Provider Abstraction

A channel should not know how a third-party provider works.

For example:

```java
interface SmsProvider {
    DeliveryResult send(SmsPayload payload);
}
```

Then:

```text
SmsChannel
     ↓
SmsProvider
   ↙       ↘
Twilio   ProviderB
```

`SmsChannel` knows:

> "I can call `provider.send(payload)`."

It does NOT know:

* Twilio SDK details
* HTTP implementation
* provider-specific request format
* provider-specific API details

This keeps provider variation separate from channel variation.

---

# 7. Channel + Provider = Two Independent Variations

There are actually two things that can vary:

```text
Channel
  SMS / Email / Push

Provider
  Twilio / ProviderB / etc.
```

Don't create combinations such as:

```text
TwilioSmsChannel
ProviderBSmsChannel
TwilioEmailChannel
...
```

Instead:

```text
SmsChannel → SmsProvider
EmailChannel → EmailProvider
```

and compose the appropriate provider during startup.

This avoids class explosion.

---

# 8. Dependency Injection / Composition

Instead of:

```java
class SmsChannel {
    SmsProvider provider = new TwilioProvider();
}
```

prefer:

```java
class SmsChannel {
    private final SmsProvider provider;

    SmsChannel(SmsProvider provider) {
        this.provider = provider;
    }
}
```

Startup/composition code creates the object graph:

```text
TwilioProvider
      ↓
SmsChannel
      ↓
NotificationRegistry
      ↓
NotificationService
```

Important principle:

> If an object needs a dependency, it should generally receive it rather than discovering/constructing it itself.

---

# 9. Registry vs Factory — Important Learning

We initially considered both.

## Factory

Factory answers:

> "Given SMS, what object should I create?"

```java
NotificationChannel create(ChannelType type)
```

Typical flow:

```text
send()
  ↓
Factory
  ↓
new SmsChannel(...)
  ↓
send()
```

A factory commonly creates a new object, but **factory does not inherently mean a new object every time**.

It could cache/reuse objects too.

---

## Registry

Registry answers:

> "Given SMS, which already-created object should I return?"

```java
registry.get(SMS)
```

Typical setup:

```java
registry.register(SMS, smsChannel);
```

Then:

```text
Request 1 → same SmsChannel
Request 2 → same SmsChannel
Request 3 → same SmsChannel
```

Again:

> Registry ≠ Singleton.

A registry commonly stores long-lived instances, but object lifecycle is a separate decision.

---

# 10. Why Registry Was NOT Automatically Better

This was an important correction.

Given:

```java
channels.put(EMAIL, new EmailChannel());
channels.put(SMS, new SmsChannel());
channels.put(PUSH, new PushChannel());
channels.put(WHATSAPP, new WhatsappChannel());
```

adding WhatsApp still requires a change.

A factory also requires:

```java
if (type == WHATSAPP)
    return new WhatsappChannel();
```

So:

> A registry is not inherently more extensible than a factory.

The real difference is:

```text
Factory → creation
Registry → lookup/registration
```

A registry becomes justified when we actually need things such as:

* dynamic registration
* plugin/module registration
* runtime replacement
* discovery
* unregistering implementations

If channels are fixed at startup, a simple injected map can be enough.

---

# 11. Object Reuse

Registry-based design often means:

```java
Map<ChannelType, NotificationChannel>
```

contains one configured instance per channel.

That is fine **if the channel is stateless/thread-safe**.

Example:

```java
class SmsChannel {
    private final SmsProvider provider;
}
```

This can safely be shared if its dependencies are also safe to share.

But if the channel contains request-specific mutable state:

```java
currentNotification
```

then sharing it across concurrent requests can create problems.

Always ask:

```text
Who creates the object?
↓
How long does it live?
↓
Can multiple requests safely share it?
```

---

# 12. Generic Notification Model

We decided to use a generic notification rather than separate:

```text
SmsNotification
EmailNotification
PushNotification
```

Conceptually:

```java
class Notification {
    NotificationId id;
    Recipient recipient;
    Content content;
    Instant createdAt;
    Map<String, Object> metadata;
}
```

---

# 13. Recipient

Initial idea:

```java
class Recipient {
    String phoneNumber;
    String email;
    String deviceToken;
}
```

We rejected this because it creates a sparse object:

```text
SMS:
phoneNumber = ...
email = null
deviceToken = null
```

and makes the generic model aware of every channel.

Instead:

```java
class Recipient {
    String value;
}
```

Examples:

```text
SMS   → "+919876543210"
Email → "user@example.com"
Push  → "device-token"
```

The channel interprets and validates the value.

Trade-off:

* More generic
* Less compile-time type safety
* Channel-specific validation becomes important

---

# 14. Content

Generic content:

```java
class Content {
    String subject;
    String textBody;
    List<Media> media;
}
```

We accepted this because the fields represent generic notification content.

Individual channels decide what they support.

For example:

```text
SMS
→ text body
→ possibly limited media support

Email
→ subject
→ text/HTML body
→ attachments

Push
→ title/body/image depending on platform
```

Don't create separate abstractions merely because a field isn't used by every channel.

---

# 15. Metadata

Metadata is information **about the notification**, rather than the actual channel-specific payload.

Possible examples:

```text
campaignId
templateId
correlationId
source
tenantId
```

Avoid putting things like:

```text
phoneNumber
email
deviceToken
TwilioMessageId
FCM-specific data
APNs-specific fields
```

into generic metadata.

Otherwise the generic model becomes secretly coupled to channel/provider details.

---

# 16. Payload Mapping

Initially, payload creation can stay inside the channel:

```java
SmsPayload payload = createPayload(notification);
```

If the mapping becomes complicated:

```java
class SmsPayloadMapper {
    SmsPayload map(Notification notification) {
        ...
    }
}
```

Then:

```text
SmsChannel
   ├── validation
   ├── SmsPayloadMapper
   └── SmsProvider
```

Principle:

> Don't create another abstraction until complexity or independent change justifies it.

---

# 17. Error Handling

We distinguished configuration errors from delivery outcomes.

### Channel not registered

```text
SMS requested
    ↓
Registry has no SMS channel
    ↓
configuration/system problem
    ↓
throw ChannelNotRegisteredException
```

Because SMS was expected to be configured.

### Delivery failure

Examples:

```text
invalid phone number
provider rejection
provider timeout
provider unavailable
```

These are delivery-level outcomes.

We discussed using:

```java
DeliveryResult
```

rather than leaking provider-specific result types.

Example:

```java
class DeliveryResult {
    Status status;
    String providerReference;
    ErrorCode errorCode;
}
```

---

# 18. Generic Result vs Provider-Specific Debugging

We initially considered returning provider-specific results for debugging.

Better separation:

```text
Application contract
        ↓
Generic DeliveryResult

Debugging / observability
        ↓
Detailed provider-specific logs/metrics/traces
```

Don't make:

```java
NotificationService
```

depend on:

```java
TwilioDeliveryResult
```

just because debugging needs more information.

The abstraction should remain generic.

---

# 19. Automatic Channel Selection

Originally:

```java
send(notification, SMS)
```

Later requirement:

> Caller shouldn't always have to choose the channel. System should determine it based on notification type/user preferences.

We can preserve the old API and add:

```java
send(notification)
```

Conceptually:

```text
send(notification, SMS)
        ↓
explicit channel
```

versus:

```text
send(notification)
        ↓
ChannelSelector
        ↓
ChannelType
```

---

# 20. ChannelSelector

We decided **not** to put channel-selection rules directly into `NotificationService`.

Instead:

```java
interface ChannelSelector {
    ChannelType select(Notification notification);
}
```

Responsibility:

> Determine which channel should be used.

It can use:

* notification type
* user preferences
* channel eligibility
* business rules

---

# 21. UserPreferenceService

`ChannelSelector` can depend on:

```java
UserPreferenceService
```

rather than having `NotificationService` query the DB.

Architecture:

```text
ChannelSelector
       ↓
UserPreferenceService
       ↓
DB / cache / remote service
```

This keeps `NotificationService` unaware of where preferences are stored.

---

# 22. User Opt-Out

We reasoned that:

```text
User opted out of SMS
```

is not necessarily a system/configuration error.

It can be modeled as:

```java
DeliveryResult {
    status = SKIPPED;
    reason = USER_OPTED_OUT;
}
```

Contrast:

```text
Channel not registered
→ configuration error
→ exception
```

versus:

```text
User opted out
→ expected business outcome
→ SKIPPED
```

---

# 23. Selection Policy

Initially `ChannelSelector` might become:

```java
if (payment) ...
else if (marketing) ...
else if (security) ...
```

Then a requirement appeared:

> Different notification types have different selection policies, and these policies will change independently.

We decided to encapsulate the varying selection behavior:

```java
interface ChannelSelectionPolicy {
    ChannelType select(
        Notification notification,
        UserPreferences preferences
    );
}
```

Possible implementations:

```text
PaymentNotificationPolicy
MarketingNotificationPolicy
SecurityAlertPolicy
```

The selector delegates to the appropriate policy.

The key reasoning was:

> **The selection algorithm varies, so encapsulate the varying algorithm.**

Do not start by thinking "Strategy pattern."

Start with the design pressure.

---

# 24. Current Architecture

```text
                         NotificationService
                                │
                   ┌────────────┴────────────┐
                   │                         │
                   ▼                         ▼
           ChannelSelector          NotificationRegistry
                   │                         │
                   │                         ▼
                   │               NotificationChannel
                   │                         │
                   │              ┌──────────┼──────────┐
                   │              ▼          ▼          ▼
                   │           SmsChannel EmailChannel PushChannel
                   │              │          │          │
                   │              ▼          ▼          ▼
                   │          SmsProvider EmailProvider PushProvider
                   │
                   ▼
          ChannelSelectionPolicy
                   │
          ┌────────┼──────────┐
          ▼        ▼          ▼
      Payment   Marketing   Security
       Policy     Policy      Policy

ChannelSelector
       │
       └──────→ UserPreferenceService
```

Supporting domain model:

```text
Notification
 ├── id
 ├── recipient
 ├── content
 ├── createdAt
 └── metadata

Recipient
 └── value

Content
 ├── subject
 ├── textBody
 └── media
```

---

# 25. Runtime Flow — Explicit Channel

```text
Caller
  ↓
NotificationService.send(notification, SMS)
  ↓
NotificationRegistry.get(SMS)
  ↓
SmsChannel.send(notification)
  ↓
validate
  ↓
create SmsPayload
  ↓
SmsProvider.send(payload)
  ↓
External SMS provider
```

---

# 26. Runtime Flow — Automatic Selection

```text
Caller
  ↓
NotificationService.send(notification)
  ↓
ChannelSelector
  ↓
UserPreferenceService
  ↓
ChannelSelectionPolicy
  ↓
SMS
  ↓
NotificationRegistry.get(SMS)
  ↓
SmsChannel
  ↓
SmsProvider
  ↓
External service
```

---

# 27. Patterns / Principles That Emerged

Don't memorize:

> "Notification system = Strategy + Factory + Registry."

Instead remember the triggers.

### Strategy

Trigger:

> Same behavior has multiple interchangeable algorithms.

Here:

```text
Channel selection algorithm varies
        ↓
ChannelSelectionPolicy
```

Mental trigger:

> **What algorithm is varying? Can I encapsulate it?**

---

### Factory

Trigger:

> Object creation is becoming complicated and callers shouldn't know concrete implementations.

Mental trigger:

> **Who should create this concrete object?**

Factory was considered for channel creation.

---

### Registry

Trigger:

> Need registration/lookup/discovery/replacement of implementations.

Mental trigger:

> **Do I actually have a registration problem, or just a lookup problem?**

Important:

> A `Map` is not automatically a Registry pattern.

---

### Dependency Injection

Trigger:

> Object needs a dependency but shouldn't create/discover it itself.

Example:

```java
SmsChannel(SmsProvider provider)
```

---

### Composition

Trigger:

> Two independent dimensions vary.

Example:

```text
Channel × Provider
```

Instead of creating every combination, compose:

```text
SmsChannel → SmsProvider
```

---

### Separation of Concerns

Different objects own different reasons to change:

```text
NotificationService
→ orchestration

ChannelSelector
→ channel decision

SelectionPolicy
→ selection algorithm

NotificationChannel
→ channel delivery behavior

Provider
→ external provider integration
```

---

# 28. Most Important Interview Lesson

The biggest takeaway from this exercise is **not the final diagram**.

The useful interview thinking was:

```text
Requirement
    ↓
What changes?
    ↓
Who owns that change?
    ↓
What should remain stable?
    ↓
What abstraction makes the variation replaceable?
```

For example:

```text
SMS / Email / Push
        ↓
delivery varies
        ↓
NotificationChannel
```

Then:

```text
Twilio / Provider B
        ↓
provider varies
        ↓
SmsProvider
```

Then:

```text
Payment / Marketing / Security selection
        ↓
selection algorithm varies
        ↓
ChannelSelectionPolicy
```

This is the pattern-recognition skill to practice.

---

# 29. Questions to Ask Yourself During Future LLD Interviews

When designing, repeatedly ask:

### Variation

* What is likely to change?
* What is changing independently?
* Are there multiple implementations of the same behavior?

### Responsibility

* Who should own this logic?
* Is this object doing more than one unrelated thing?
* Am I putting business logic into an orchestrator?

### Coupling

* Does this class know too much about concrete implementations?
* Does it know provider-specific details?
* Can I change one component without modifying unrelated components?

### Abstraction

* Does this interface exist because there is genuine variation?
* Or am I creating an interface just because "clean code" says so?

### Lifecycle

* Who creates this object?
* How long should it live?
* Can it safely be shared across requests?
* Is it stateless/thread-safe?

### Complexity

* Is this requirement actually present?
* Am I designing for a hypothetical future?
* Can I remove an abstraction because there is currently no design pressure?

---

# 30. One-Line Revision Sheet

```text
NotificationService
→ orchestrates

Registry
→ finds registered implementation

ChannelSelector
→ decides which channel

SelectionPolicy
→ encapsulates changing selection algorithms

NotificationChannel
→ owns channel-specific delivery

Provider
→ owns external-provider integration

PayloadMapper
→ added only when payload construction becomes complex

Notification
→ generic notification data

Recipient
→ generic recipient value

Content
→ generic content

Metadata
→ cross-cutting notification information, not provider/channel-specific data
```

## Core mental model

> **Don't ask "Which pattern should I use?"**

Ask:

> **What varies? What should remain stable? Who owns the variation? How can I make that variation replaceable?**

The pattern name should come **after** the design, not before it.



# Distributed system considerations:
In-process → asynchronous: API/service publishes a notification event to a message broker (Kafka/SQS/RabbitMQ) instead of directly calling SMS/Email providers.
Workers: Dedicated consumers process notifications and call SmsProvider, EmailProvider, etc.
Retries: Transient provider failures are retried with exponential backoff.
DLQ: Permanently failed messages go to a dead-letter queue.
Idempotency: Prevent duplicate notifications when messages are retried/redelivered.
Rate limiting: Respect provider and internal per-user/channel limits.
Provider failover: e.g. Twilio fails → another SMS provider, if the product requires it.
Persistence: Store notification status/history (PENDING, SENT, FAILED, etc.).
Observability: Metrics, structured logs, tracing, provider latency/error rates.
Scalability: Multiple workers/partitions and horizontal scaling.
User preferences: Opt-outs, channel preferences, quiet hours, etc.
Reliability: Timeouts, circuit breakers, backpressure, graceful degradation.