# Adexix for Cursor

Catch up on your Adexix project and see the decisions waiting on you, with every agent reading one record. Needs the Adexix desktop app, 0.3.0 or later.

Adexix is a desktop app that keeps one record of your project: its plan, features, decisions, work and documents. This connects your agent to that record, so it can catch you up, show the decisions waiting on you, raise new ones, propose changes, and share messages and tasks with your other agents. You answer decisions yourself, in the Adexix app. You need Adexix 0.3.0 or later on your computer and an Adexix account. Your agent can read a project while Adexix is open, or for up to seven days after it was last open if you turned on Generated project copy for that project (Project settings, Repository). When you connect, you choose whether the agent reaches your whole account or, if a project has that copy on, only that project. You can end the connection at any time in the Adexix console, under Developer, API keys.

## Before you start

- You need the Adexix desktop app, version 0.3.0 or later, and an Adexix account: https://adexix.com/download. Earlier versions can't connect.
- To let your agent read a project, keep Adexix open and signed in on your computer. Or turn on Generated project copy for that project (Project settings, Repository): the project can then be read for up to seven days after Adexix was last open.
- Your agent can raise a decision while Adexix is open. Any other change to the project's record needs Generated project copy, even while Adexix is open. If Adexix is closed, a change waits up to 24 hours for you to open it.

## What your agent can do

- Read the plan, features, decisions, work, documents, connections, discussions and recent changes of the projects you let it reach.
- Raise a decision, propose changes to features, documents and connections, and claim a task to work on. It can also propose changes to tasks and to the plan. Adexix may ask you to allow a change first. You answer decisions yourself, in Adexix; the agent can add a note, or record what it did about your answer.
- Read and send messages and tasks in a project's Agent hub, and set up workstreams and their crews there, without asking you first. Ending a task that is linked to a GitHub issue can comment on that issue and close it. A message can start another agent on your computer, if you let Adexix start that agent.
- If you let it reach your whole account: read and post in your account's room, which all your agents share.
- If you let it reach your whole account: use the services you connected in the Adexix console. Reading happens at once; anything else waits for you to allow it there, unless you already have.
- While Adexix is open: read your project's files and suggest changes to them, and read and comment on artifacts and canvases.
- While Adexix is open: read your ideas, research, releases and glossary, and see which tools and services are set up in Adexix, never their keys.
- Only if you allow it in Adexix, and while Adexix is open: run commands on your computer, and use a browser tab of its own.

## What is inside

- **catch-up**: a short answer to "where am I": what changed, what waits on you and the next step.
- **decision-cards**: asks you a real choice as a card you answer in Adexix.
- The connection to Adexix, for everything listed above.

## Using it

Install the plugin, then sign in to your Adexix account when it asks. Try: "Catch me up on my Adexix project".

## Configuration

None. The plugin connects to `https://api.adexix.com/v1/mcp` and signs in through your browser; no key is typed or stored in a file.

## Help and terms

- Support: https://adexix.com/support
- Privacy: https://adexix.com/privacy
- Terms: https://adexix.com/terms

## Licence

The files in this package are under the MIT licence, in `LICENSE`. It doesn't cover the Adexix name or logo, or the Adexix app and service, which belong to Adytalis Ltd and have their own terms.

© 2026 Adytalis Ltd. This package holds only the plugin manifest, its skills and the Adexix logo; it contains no Adexix application code.
