# ApprovePost

ApprovePost is a client approval tool for social media posts, made for freelance social media managers and small agencies. You send the client one private link, and the client approves each post or requests changes without creating an account. ApprovePost does not schedule or publish posts.

## What the plugin does

- **Prepare a review:** turn a content plan into draft posts, check them with you, and get a review link.
- **Process feedback:** read decisions and comments, draft revisions, start a new round, and export approved posts as JSON or CSV.

Claude is instructed to ask before sending anything to a client, creating or replacing a review link, or changing or removing existing content. Check the drafts before they reach a reviewer.

## Setup

1. Install the plugin.
2. Connect ApprovePost and sign in with your own account. If no prompt appears, add a custom connector with the URL https://approvepost.app/api/mcp

## Try

- "Prepare this content plan for client approval"
- "What did the client say? Draft the revisions"
- "Export the approved posts as CSV"

## Data

The plugin contains instructions and one remote connection, to https://approvepost.app/api/mcp. It runs no local code. Data needed for your requests, such as client names, captions, dates and media links, is sent to ApprovePost. Tool results go to the AI app you use, under that app's terms. You can revoke access under Settings, AI agents & API.

## Limits

Plan limits apply; see [pricing](https://approvepost.app/pricing). Chat attachments usually cannot be passed to the connection, so use public links or upload in the web app.

## Legal and support

- [Privacy Policy](https://approvepost.app/privacy)
- [Terms & Conditions](https://approvepost.app/terms)
- [Contact](https://approvepost.app/contact)
- [Website](https://approvepost.app/)

The MIT license applies to the plugin files only. The ApprovePost service and brand are governed by the Terms.
