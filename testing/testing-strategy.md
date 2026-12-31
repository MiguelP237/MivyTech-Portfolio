[Français](testing-strategy.fr.md) | **English**

# Testing and software quality

MivyTech uses automated testing to support reliable application behavior and regression prevention.

## Testing layers

| Layer | Purpose |
| --- | --- |
| Unit tests | Verify isolated business logic |
| Integration tests | Verify interactions between application components |
| End-to-end tests | Exercise user workflows with Playwright |
| Continuous integration | Automate checks with GitHub Actions |

Vitest and Playwright are part of the project toolchain.

## Representative workflow coverage

The following screenshots illustrate scenarios relevant to end-to-end validation; they do not independently establish test pass results.

- [Booking availability](../screenshots/desktop/booking-availability.png)
- [Payment review](../screenshots/desktop/booking-payment-review.png)
- [Rescheduling](../screenshots/desktop/booking-rescheduled.png)
- [Cancellation](../screenshots/desktop/booking-cancelled.png)
- [Account verification](../screenshots/mobile/email-verification.png)
- [Rate limiting](../screenshots/desktop/rate-limiting.png)

## Quality priorities

Regression checks should emphasize transaction consistency, duplicate request handling, authorization boundaries and integration failures. Test counts and coverage metrics are omitted until a current, reproducible report is available.

[Return to portfolio](../README.en.md)
