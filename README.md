# bingkai

An Android browser that carries its own mail, chat, feeds and podcasts, so a page never has to
choose between a form, a `mailto:` link and a feed: the client can do all three.

Nothing is built yet. This repository holds the plan.

**Roadmap:** [Bingkai roadmap](https://github.com/users/irvan-putra/projects/PROJECT_NUMBER) - one
item per issue, and each issue holds the detail.

## Why a browser

A site that wants to keep in touch with you offers one of three doors: a signup form, a `mailto:`
link, or a feed. Which one it offers depends on what the visitor's browser can do with it. A
browser that can do all three makes that choice a convenience for the page rather than a limit on
the visitor.

- **Mail.** An email client with an account, a mailbox and compose. A `mailto:` link opens compose
  with the subject and body the page already filled in (RFC 6068).
- **Chat.** DeltaChat, chat over mail, in the same app.
- **Feeds.** An RSS/Atom reader, with the feed discovered from the page itself
  (`rel="alternate"`).
- **Podcasts.** A podcast is a feed with enclosures, so it is the same subscription with a player:
  download, queue, resume, and the show notes that are already in the feed.

The missing piece is the one a page cannot ask for today: to declare that it takes subscriptions,
so the browser can offer it. That gap, and what a browser would have to specify to close it, is
what this Kaji note works through:
[Newsletter signup: the form, the mailto, and what each proves](https://vanipy.com/kaji/newsletter-form-vs-mailto/).

## Not built yet

No app code, no build, no release. The roadmap is the plan: the browser shell, the four channels,
the `mailto:` handoff, the subscribe affordance, one local store for all of it, and the checks that
come with the first commit. Each is an issue.

## When it exists

An Android app, package `com.vanipy.bingkai`, built in the open in this repository. Chat runs on
[DeltaChat](https://delta.chat/), so the app carries one messaging protocol rather than inventing a
second one.

## License

GPL-3.0 (see [LICENSE](LICENSE)).

---

Built with AI assistance. Not everything by Irvan.
