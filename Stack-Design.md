# General
**Hosting**: Digital Ocean

**Backend**: Rails

**DB**: Something relational, probably Postgres

**Frontend**: Something modular, probably Vue or React


# Feature-Specific
## Core
**Payment**: If no user-relation is needed, we can probably just setup a Stripe or Paypal embed for Mona

**User-Login**: Either homemade, or possibly third-party (eg. Google or Facebook login)

**User Profiles**: Homemade

**Events**: Either homemade or possibly third-party (eg. Google Cal embed)

## Reach
**File Storage**: For resource files, most likely Google drive

**Communication**: Mail chimp for correspondence

**Group access levels**: homemade

**User Involvement**: Need to log transactions for user-specific and aggregate user analytics

**Messaging**: Will need further research of available APIs or homemade using actioncable

**Search**: ElasticSearch fits well with Rails
