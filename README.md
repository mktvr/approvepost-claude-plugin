# ApprovePost

ApprovePost helps social media freelancers and small agencies get client approval. You prepare posts, your client opens one private review link, and approves each post or asks for changes. The client needs no account.

This plugin adds two skills and connects Claude to the ApprovePost server at `https://approvepost.app/api/mcp`.

## What you can do

- **Turn a content plan into a review.** Paste a plan or share a document or spreadsheet. Claude shows you the posts, points out missing fields, past dates and likely typos, and creates the approval request once you agree.
- **See where each post stands.** Approved, changes requested or still waiting, with your client's comments next to the right post.
- **Send the next round.** Compare old and new captions and send revisions back on the same link.
- **Move approved posts to your scheduler.** Export captions, dates and temporary media links as CSV or JSON.

Your client can review images, videos and carousels, with previews for Instagram, Facebook, TikTok, YouTube, LinkedIn, X, Pinterest, Reddit and Threads.

## What the tools can send, delete and change

The ApprovePost server has tools that act on your account:

- **Send.** `send_for_review` shows your draft posts to your client. `start_new_round` sends revised posts back. No tool can take them back. On the Free plan, the first send of a request uses one of your review sends.
- **Delete.** `remove_post` permanently deletes a post your client has not decided on. `cancel_media_upload` deletes an upload that is not in a post yet. `attach_media` can replace the images or video on a post.
- **Change.** `create_client`, `create_approval_request`, `create_media_upload` and `add_posts` add data. `update_post` overwrites the text, platforms, format or date of a post.
- **Share access.** `send_for_review` and `get_share_link` can create the review link. Anyone who has it can view the posts and respond. `rotate_share_link` replaces it, and the old link stops working.
- **Fetch.** `create_media_upload` can download an image or video from a public link you give it.

The other tools only read: your account usage, clients, approval requests, feedback and approved posts.

No tool publishes to social networks, takes a payment, emails your client, or approves or comments for your client.

## Try asking

- "Prepare this content plan for client approval"
- "Which approval requests are still waiting for a client?"
- "What did the client say? Draft the changes"
- "Export the approved posts as CSV"

## Get started

1. Install the plugin.
2. Connect ApprovePost and sign in. You can create a free account without a credit card. If you do not see a sign-in prompt, add a custom connector with the URL `https://approvepost.app/api/mcp`.
3. Ask Claude to prepare your first review.

The Free plan covers 2 approval requests in total, with up to 10 posts each. See [pricing](https://approvepost.app/pricing) for current plans and limits.

## You stay in control

- The skills tell Claude to ask you before it sends posts to a client, creates or replaces a review link, or changes or removes content.
- You share the review link yourself. Send it only to your client.
- When you connect, you choose read-only access or allow changes.
- You can disconnect at any time in ApprovePost under Settings, AI agents & API.

## Data

The plugin runs no code on your computer. It sends ApprovePost what is needed for your request, such as client names, captions, dates and media links. Tool results go to the AI app you use, under that app's terms. ApprovePost does not receive your whole chat. See the [Privacy Policy](https://approvepost.app/privacy).

## If something does not work

- **Sign-in does not finish.** Remove the connection, add it again and sign in with the account that owns your approval requests.
- **A file from the chat is not added.** Claude usually cannot pass attached files to ApprovePost. Use a public link, or upload the file in the web app.
- **A video is still processing.** Wait a minute and ask Claude to add the post again.
- **A post cannot be changed.** Posts waiting for your client and approved posts are locked. Add a new post instead.
- **A request is gone or closed.** ApprovePost keeps requests for a limited time after the last activity, depending on your plan.

Still stuck? [Contact support](https://approvepost.app/contact) or write to support@approvepost.app.

## Links

- [Setup guide and tool list](https://approvepost.app/mcp)
- [Privacy Policy](https://approvepost.app/privacy)
- [Terms of Service](https://approvepost.app/terms)
- [Website](https://approvepost.app/)

The MIT license applies to the plugin files only. The ApprovePost service and brand are covered by the Terms.
