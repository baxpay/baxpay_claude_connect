# Changelog

## Next

- The plugin for Claude hands the key over under the name that Claude's directory accepts, and never looks at one that lies in the environment. Nothing changes in the package for other assistants.

## 1.0.1

- A field that a tool doesn't know is refused, with the names of the right ones. Before, it was ignored: a test payment asked to be declined with a wrong field was paid.

## 1.0.0

- First version on npm. Twelve tools: search and read the guides, create, pay and refund test payments, and look at payments, events, API requests and webhooks. A live key can only look.
