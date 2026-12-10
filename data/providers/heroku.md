# Heroku retirement and end of life dates

Every dated retirement, removal and end of life for Heroku that [Since.dev](https://since.dev) tracks, as of Dec 10, 2026. Each date has its own page on [since.dev](https://since.dev/calendar), linked from "What". The same data as JSON is in [`heroku.json`](heroku.json).

## Coming up

| Date | What | Platform | Replacement | Source |
| --- | --- | --- | --- | --- |
| Dec 21, 2026 | [Heroku: ACM certificate key type from RSA to ECDSA P-256 (new default)](https://since.dev/calendar/heroku/acm-certificate-key-type-from-rsa-to-ecdsa-p-256) |  | `Enable the acm-rsa-cert feature to keep RSA certificates for the app before December 21, 2026, or use acm-ec-cert on Cedar-generation Private Spaces.` | [source](https://devcenter.heroku.com/changelog-items/3898) |
| Apr 30, 2027 | [Heroku heroku-22: end of life 2027-04-30](https://since.dev/calendar/heroku/heroku-22) |  | `Upgrade to a newer stack as soon as possible.` | [source](https://devcenter.heroku.com/changelog-items/3904) |

## Passed

| Date | What | Platform | Replacement | Source |
| --- | --- | --- | --- | --- |
| Nov 16, 2026 | [Heroku: Automated Certificate Management certificate renewal timing (behavior change)](https://since.dev/calendar/heroku/automated-certificate-management-certificate-renewal-timing) |  |  | [source](https://devcenter.heroku.com/changelog-items/3906) |
| Nov 11, 2026 | [Heroku: Automated Certificate Management retry timing for failing certificates (behavior change)](https://since.dev/calendar/heroku/automated-certificate-management-retry-timing-for-failing-certificates) |  | `Run heroku certs:auto:refresh to retry sooner than the 6-hour wait` | [source](https://devcenter.heroku.com/changelog-items/3905) |
