# Domain model

Draft of the persisted trip model. It is not implemented yet; the search-side model
that feeds it lives in `agent/domain/search.py`.

```mermaid
classDiagram
    direction TB

    class User {
        +UUID id
        +String username
        +String email
        -String passwordHash
        +DateTime createdAt
        +DateTime updatedAt
        +Boolean isActive
    }

    class Trip {
        +UUID id
        +Date startDate
        +Date endDate
        +Integer partySize
        +Long budgetMinor
        +String budgetCurrency
        +TransportMode primaryTransport
        +Boolean returnsToOrigin
        +DateTime createdAt
    }

    class TripPost {
        +UUID id
        +String title
        +String body
        +String language
        +List~String~ tags
        +Visibility visibility
        +Boolean consentTraining
        +DateTime createdAt
    }

    class Destination {
        +UUID id
        +String name
        +String canonicalKey
        +String countryCode
        +Decimal latitude
        +Decimal longitude
        +String externalSource
        +String externalId
    }

    class TripDestination {
        +UUID id
        +Integer position
        +Date arrivalDate
        +Date departureDate
    }

    class Place {
        +UUID id
        +String name
        +String address
        +Decimal latitude
        +Decimal longitude
        +String url
        +String externalSource
        +String externalId
    }

    class Experience {
        <<abstract>>
        +UUID id
        +String note
        +DateTime occurredAt
        +DateTime createdAt
    }

    class Accommodation {
        +AccommodationType type
        +Date checkIn
        +Date checkOut
    }

    class Restaurant {
        +RestaurantType type
        +String priceRange
    }

    class Attraction {
        +Integer durationMinutes
        +AttractionType type
    }

    class Transportation {
        +String providerName
        +departureAt() DateTime
        +arrivalAt() DateTime
    }

    class TransportSegment {
        +UUID id
        +Integer position
        +TransportMode mode
        +String line
        +DateTime departureAt
        +DateTime arrivalAt
    }

    class Review {
        +UUID id
        +Integer rating
        +String comment
        +DateTime createdAt
    }

    class Expense {
        +UUID id
        +Long amountMinor
        +String currency
        +ExpenseCategory category
        +DateTime spentAt
    }

    class Visibility {
        <<enumeration>>
        PRIVATE
        PUBLIC
    }

    class TransportMode {
        <<enumeration>>
        BUS
        TRAIN
        FLIGHT
        OTHER
    }

    class ExpenseCategory {
        <<enumeration>>
        TRANSPORT
        LODGING
        FOOD
        ACTIVITY
        OTHER
    }

    User "1" --> "0..*" Trip : owns
    Trip "1" --> "1" Destination : origin
    Trip "1" *-- "1..*" TripDestination : stops
    TripDestination "0..*" --> "1" Destination : destination
    Trip "1" *-- "0..1" TripPost : post

    Trip "1" *-- "0..*" Experience : experiences
    Experience <|-- Accommodation
    Experience <|-- Restaurant
    Experience <|-- Attraction
    Experience <|-- Transportation
    Experience "0..*" --> "0..1" TripDestination : during

    Place "0..*" --> "1" Destination : located_in
    Accommodation "0..*" --> "1" Place : at
    Restaurant "0..*" --> "1" Place : at
    Attraction "0..*" --> "1" Place : at

    Transportation "1" *-- "1..*" TransportSegment : segments
    TransportSegment "0..*" --> "1" Place : from
    TransportSegment "0..*" --> "1" Place : to

    Experience "1" *-- "0..1" Review : review
    Trip "1" *-- "0..*" Expense : expenses
    Experience "1" --> "0..*" Expense : expenses

    note for Transportation "One purchased ticket. departureAt and arrivalAt come from its first and last segment."
    note for Trip "returnsToOrigin: the last leg goes back to the origin."
    note for Expense "When linked to an experience, expense.trip must equal expense.experience.trip."
```

## Changes from the first draft

| Change | Why |
| --- | --- |
| `TransportSegment` goes from one `Place` to another `Place`, replacing `Transportation` from/to `Destination` | A city is not enough to plan a connection: Paris can mean Bercy or Orly. A station is a `Place`, so no new class is needed. |
| `Transportation` holds one or more `TransportSegment`s | A train with a change in Lyon is one ticket with one price. The ticket, not each leg, owns the `Expense`. Its times come from its segments, so they cannot disagree. |
| `Trip.returnsToOrigin` | The first draft had an origin and stops but did not say whether the trip comes back. |
| `TripPost` split out of `Trip` (title, body, language, tags, visibility, consent) | Planning and published content change for different reasons; search only needs the planning part. |
| `User.updatedAt` | Matches the implemented user model. |

## Bridge from search to the trip

When a user picks an offer found by the agent, it is copied into the trip at that moment,
because offers are temporary quotes:

| Search model (`agent/domain/search.py`) | Trip model |
| --- | --- |
| `TripRequest` (origin, stops, party size, budget) | `Trip` + `TripDestination` |
| `Offer` | `Transportation` |
| `Segment` | `TransportSegment` |
| `Stop` | `Place` |
| `Destination` | `Destination` |
| `Offer.price` | `Expense` with category `TRANSPORT` |
