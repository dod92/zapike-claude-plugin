# Zapike for Claude

Zapike is a social media scheduling and analytics tool for teams. This plugin connects Claude to
your Zapike account, so you can plan, write and schedule posts from a conversation.

## What Claude can do

- Show what is scheduled, what failed and what is waiting for approval.
- Summarise how your channels and posts performed.
- Write and schedule posts for your channels, several at a time, with images and videos from
  your Zapike media library or ones you attach in the chat.
- Save post ideas to your Ideas board.

Every post Claude schedules waits for a person to approve it in Zapike. Claude cannot publish on
its own, and it cannot edit or delete posts. It only sees what your Zapike account can see, and
your Zapike plan's limits apply.

## Getting started

1. Install the plugin and connect Zapike when Claude asks. You sign in to Zapike and choose
   Allow access. No API key is needed. In Claude Code, install it with:

   ```text
   /plugin install zapike --marketplace dod92/zapike-claude-plugin
   ```

2. Ask something like "What's scheduled in Zapike for next week?" or "Write three posts about
   our spring menu and schedule them for next week."
3. Open Zapike to approve the posts Claude scheduled.

You need a Zapike account. The connector works on every Zapike plan, including the free one.
To make a connection read-only or to disconnect it, go to Profile, then AI assistants, in Zapike.

## What's in this plugin

- A connection to Zapike's server at `https://zapike.com/mcp`, which signs you in with OAuth.
- A getting-started skill that tells Claude how to use Zapike well.

## What data this plugin sends

The plugin runs no code on your computer. It has no hooks or scripts. It only tells Claude how
to reach Zapike and how to use it well.

- When you ask for something that needs Zapike, Claude sends a request to Zapike's server at
  `https://zapike.com/mcp`. The request holds what the job needs: the workspace and channels
  you chose, the text and times of the posts or ideas you asked Claude to save or schedule, and
  any image or video you asked it to add to your media library.
- If Claude cannot pass a file to Zapike directly, it uploads the file to an upload address that
  Zapike provides for your media library.
- Zapike sends back what Claude asked for and your account can see: workspaces, channels, posts,
  ideas, media and analytics. Claude uses it in your conversation.
- You sign in on Zapike's own page with OAuth. The plugin holds no password and no API key.

The plugin sends data to no other service. Zapike's privacy policy, linked below, covers how
Zapike handles what it receives.

## Help and privacy

- Guide: https://zapike.com/guides/ai-assistants
- Support: hello@zapike.com
- Privacy policy: https://zapike.com/privacy
- Terms of service: https://zapike.com/terms
