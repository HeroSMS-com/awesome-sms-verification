# Comparison

This table compares SMS verification and virtual number providers using neutral, checkable criteria. Where a fact is not clearly documented, the table uses "—" or "varies" instead of guessing.

| Provider | Coverage (countries) | Number type | API | Refund policy | Payment methods | Best for |
| :-- | :-- | :-- | :-: | :-- | :-- | :-- |
| **5SIM** | varies by country and service | mixed | Yes | varies by order conditions | varies | Multi-country SMS verification and API workflows |
| **HeroSMS** | 180+ countries, as documented | non-VoIP / physical SIM | Yes | auto refund when SMS is not received, subject to provider terms | online payment available | Privacy-focused SMS verification, OTP reception, QA testing |
| **OnlineSim** | varies by country and service | mixed | Yes | refund requests are reviewed case by case | varies | Number rental and repeat OTP workflows |
| **SmsPool** | varies by country and service | mixed | Yes | varies | varies | General SMS verification and testing |
| **TextVerified** | United States, as documented | — | Yes | varies | varies | Account verification workflows |

## Notes

- Coverage depends on the country, the target service, and current stock.
- Non-VoIP numbers are usually tied to physical SIM infrastructure and may be preferable when stable code delivery matters.
- API support is useful for QA, automation, and repeat verification workflows.
- Refund policies differ by provider, and auto refund is worth looking for when failed deliveries are a concern.
- Payment methods are not listed unless they are clearly documented by the provider.

## How to read this table

Use this table as a quick decision aid, not as a ranking. If you need more detail, compare providers on their official pricing pages and API docs, then check the buyer guide in [choosing-a-provider.md](choosing-a-provider.md).
