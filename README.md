# AI integration builder

A customer pastes a link to an app’s API docs, AI builds a connector for users and usage data, and the customer approves the results without reading code.

This is a product concept I worked on for a Product Manager take-home task, using Calendly as the example. It is not a CloudEagle product. All people and numbers are sample data.

**[Try the prototype](https://akbehera07-debug.github.io/ai-integration-builder/)** · [Read the proposal](docs/proposal.pdf)

![Test results screen](design/screens/04-test.png)

## How it works

1. Paste the docs and choose users, usage or both.
2. Review what the AI found about sign-in, data, paging and rate limits.
3. Connect with read-only access.
4. Check the test results and a data preview.
5. Approve, then sync daily with pause and rollback.

## Key decisions

- Customers check results, and the platform checks the code.
- AI writes only the app-specific part. Sign-in, retries, paging and logging are fixed code.
- Docs are treated as information, so instructions hidden in them are ignored.
- No AI runs during syncs.

## Screens

| Screen | |
|---|---|
| Start | [Docs](design/screens/01-docs.png), [Review](design/screens/02-review.png), [Connect](design/screens/03-connect.png) |
| Ship | [Test](design/screens/04-test.png), [Approve](design/screens/05-approve.png), [Live](design/screens/06-live.png) |
| Failures | [Unsafe code](design/screens/07-unsafe-code-blocked.png), [API changed](design/screens/08-api-changed.png) |
| Mobile | [Phone approval](design/screens/09-phone-approval.png) |

Figma file: [design/integration-builder.fig](design/integration-builder.fig)

## Success measures and first release

Proposed, not yet tested:

- Share of connectors that pass all tests without an engineer.
- Time from pasting docs to an approved connector.
- Share of syncs that succeed.
- AI and review cost per connector.

A first release would cover read-only access for a few heavily requested apps, with an engineer reviewing each one. The model should see API docs and mock results only, never customer records.

## Running it

Open `index.html` in a browser and choose the saved result. Live generation with Claude works only when the page runs inside Claude.

## Limits

Mock data only. Real sign-in, the key vault and the real-data sample are designed but not built. The prototype cannot fetch a docs link, so you paste the text.

## Author

**Amit Kumar Behera** · akbehera11@gmail.com · NIT Rourkela

