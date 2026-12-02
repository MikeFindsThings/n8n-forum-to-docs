# Forum-to-docs agent for n8n

An n8n workflow that takes a solved thread from the n8n community forum, figures out whether the accepted answer points to something missing from the docs, and if so drafts a docs update for a human to approve.

![Workflow](forum-to-docs-workflow.png)

## Why I built it

A lot of the best documentation for any product ends up buried in forum answers. Someone asks a question, a community member or staffer answers it from the source code or experience, the thread gets marked solved, and the next person with the same question never finds it. I've wanted a workflow that closes that loop at my own job for a while, so I built it in n8n against n8n's own forum and docs.

Two rules shaped the design:

- **Only solved threads.** The workflow only takes answers marked as the solution, so it doesn't turn guesses into docs.
- **Read the answer, not the tag.** Almost every forum thread carries a "bug" tag whether it's a bug or not, so the workflow decides bug vs. docs gap by reading the accepted answer itself.

## How it works

1. **Hand it a solved thread** (Form Trigger). Paste the thread URL, the question and the accepted answer. Threads are fed in by hand rather than scraped, to respect the forum's terms on automated access.
2. **Answer classifier** (Information Extractor, Claude Haiku). Sorts the answer into how-to, bug or release fix, or third-party issue, and pulls out the individual claims the answer makes. Only how-to answers continue.
3. **Docs gap checker** (AI Agent, Claude Sonnet, n8n docs MCP server). Checks each claim against the live n8n docs using the docs MCP server, limited to its search and read-page tools. Each claim is marked covered, partly covered, missing or external (behavior of a third-party service rather than n8n). The verdict only counts core, non-external claims, so an answer that's already documented stops here as a findability issue rather than a gap.
4. **Docs writer** (LLM chain, Claude Sonnet). Pulls the n8n-docs style guide at run time and drafts the new or updated section, where it belongs on the page, and a PR title and summary.
5. **Judge** (LLM chain, Claude Opus). A different, stronger model than the writer. It traces every claim in the draft back to the forum answer or the existing docs, checks for contradictions, and does a closed-book check that someone following only the draft would reach the same fix. Drafts that fail go to a "Needs a human" branch.
6. **Approve by email** (Gmail send-and-wait). Sends the draft for approval and waits for a yes or no.
7. **Save draft to GitHub** (GitHub, create file). Approved drafts are committed as Markdown, with the source thread and gap details in a metadata comment at the top. Nothing is opened as a PR upstream automatically; that stays a human decision.

## Test threads

I picked test cases by reading ten recently solved threads by hand. Three were real documentation gaps, two were bugs fixed in a release, three were already covered, one was a minor UI gap and one was a third-party tool issue.

| Thread topic | Expected | Result |
|---|---|---|
| Password-protected PDFs in Extract From File | Gap | Draft approved and committed |
| Assistant reasoning effort on a custom OpenAI-compatible endpoint | Gap | Draft approved and committed |
| Removing a Gmail label from a thread (control) | Already covered | Stops at the gap check |

The control thread turned out to be the most useful test. It first came back as partly covered because the gap checker counted Gmail API behavior as a docs gap, and the judge caught the resulting draft before it went anywhere. That's what led to the core/external split in the gap checker.

## Running it yourself

1. Import `forum-to-docs.json` into n8n (tested on n8n Cloud 3.4.1).
2. Add credentials for Anthropic, Gmail and GitHub (a fine-grained token with Contents read/write on one drafts repo is enough).
3. Set the approval email address and the drafts repo in the Gmail and GitHub nodes.
4. Open the form and paste in a solved thread.

## What I'd add next

- A scheduled pull of newly solved threads instead of the manual form, if the forum's terms allow it.
- Counting repeat questions, so a gap asked about five times ranks above one asked once.
- Opening the PR against n8n-docs directly once a human approves.
