<img src="assets/logo.png" alt="A Tale for You" width="96" height="96">

# Make a picture book with your AI assistant, and print it

A free skill and an MCP server for making a children's picture book in Claude, ChatGPT, Gemini and other assistants. The skill takes you from an idea to finished pages with the assistant you already have. The server puts the pages together and shows you the book, which you can have printed as an A4 hardback. Both are by [A Tale for You](https://www.ataleforyou.com), a small Swedish publisher of picture books made to order.

- **Address:** `https://www.ataleforyou.com/mcp/print` (streamable HTTP)
- **Login:** none. No key, no account, nothing to install. (A marketplace that asks for a sign-in has [two addresses](#connect-it) instead.)
- **Price:** the tools are free. You pay only if you order a printed book, and you do that on ataleforyou.com, never in the chat.
- **Registry name:** `com.ataleforyou/picture-books` in the [official MCP registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.ataleforyou)

![The cover and a spread of Leo in Space, a picture book from A Tale for You](assets/leo-in-space.jpg)

## Add the skill

```bash
npx skills add ataleforyou/picture-book-mcp --skill picture-book
```

That works in Claude Code, Codex, Cursor and other assistants that read skills. You can also copy [`skills/picture-book/SKILL.md`](skills/picture-book/SKILL.md) yourself: it is one page of plain text.

It helps you write the words, keep the characters alike, make the pictures or the prompts for them, and look the book through. The files are yours, to keep or to print wherever you like. Printing with us is one choice at the end.

## Two ways to make a book

**A personalised story about a child you know.** Agree with the assistant on the child's age, a theme, a drawing style and what should happen. You get a link to the book maker with those choices already made. The child's name and photo are added there, never in the chat. The shop then writes the story and draws the pictures with AI, and you see your child and the cover before you pay.

**A book you make yourself.** Write the story and make the pictures in the conversation, or bring a finished PDF. The book is put together, shown to you page by page, and gets a page of its own where you read it through, change it and order it. A person looks through every one of these books before it is printed.

## Tools

| Tool | What it does |
|:--|:--|
| `plan_picture_book` | Answers a link to the book maker with age, theme, lesson, style and idea already chosen |
| `print_picture_book` | Puts a book together from a cover, 10 to 24 pictures and their words, or from a PDF |
| `preview_picture_book` | Shows the whole book: its cover and every spread |
| `get_print_price` | Answers what a printed book costs in your country, before shipping |

None of the tools orders or charges anything.

## Connect it

**Claude** (web, desktop, phone): Settings, Connectors, Add custom connector, and paste the address. For printing only there is also a [listing in Claude's directory](https://claude.ai/directory/a-tale-for-you).

**Grok:** [grok.com/connectors](https://grok.com/connectors), New Connector, Custom, and paste the address.

**Marketplaces that ask for a sign-in** (Grok's and Cursor's): they list a tool that creates anything only for a user who has signed in, so there the same tools stand at two addresses, which [`mcp.json`](mcp.json) names.

- `https://www.ataleforyou.com/mcp/print/read`: `plan_picture_book` and `get_print_price`. They only read, and ask for no login.
- `https://www.ataleforyou.com/mcp/print/make`: the tools that put a book together and show it. You sign in once with a code mailed to your e-mail address. No account is made, and the address is used for nothing but the code.

**ChatGPT:** with developer mode on, add an app with the address above and no authentication.

**Claude Code**

```bash
claude mcp add --transport http picture-book https://www.ataleforyou.com/mcp/print
```

or as a plugin, with the skill that tells the assistant how to make a good book:

```bash
claude plugin marketplace add ataleforyou/picture-book-mcp
claude plugin install picture-book-maker@ataleforyou
```

**Codex**

```bash
codex mcp add picture-book --url https://www.ataleforyou.com/mcp/print
```

**Gemini CLI**

```bash
gemini extensions install https://github.com/ataleforyou/picture-book-mcp
```

**Cursor and other clients**

```json
{
  "mcpServers": {
    "picture-book": {
      "url": "https://www.ataleforyou.com/mcp/print"
    }
  }
}
```

## Things to ask

- Plan a pirate picture book for a 4-year-old, in watercolour, about finding treasure in the sandpit.
- Write a 10-spread picture book about a fox who cannot sleep, draw a portrait cover and one portrait picture per spread, and get it ready to print.
- I have a finished picture book as a PDF. Print it as a hardback.
- What does a printed hardback picture book cost if I live in the UK?

## Questions

**Can every assistant hand over its pictures?** No. A picture or PDF has to have an https address the assistant can pass on. Where it has none, the assistant gives you the [upload page](https://www.ataleforyou.com/print-your-own-book) instead, and you add the files there.

**What are the limits?** Ten to 24 spreads. Pictures are JPEG, PNG or WebP, 512 to 4096 pixels a side, best in portrait and 1024 x 1536 or larger. The words are printed on the facing page, so leave them out of the pictures. A PDF's first page is the cover, and the 10 to 48 pages after it are printed as they are.

**Where do you deliver?** Most of Europe, the United States, Canada, Mexico, Australia, New Zealand, Japan, Hong Kong and the United Arab Emirates. `get_print_price` answers for your country.

**What happens to what I send?** It is used to show and print your book. A book that is not ordered is deleted after 30 days. See the [privacy policy](https://www.ataleforyou.com/privacy-policy).

**Whose pictures may I send?** Only ones you made or may use.

## What is in this repository

Only what an assistant needs: the skill, the plugin manifests and the registry entry. The server is hosted, and its code is not here.

| File | For |
|:--|:--|
| `plugin.json`, `mcp.json` | Assistants and marketplaces that read the [Agent Plugins](https://agent-plugins.org) format: the two addresses above |
| `.claude-plugin/` | Claude Code |
| `gemini-extension.json` | Gemini CLI |
| `server.json` | The MCP registry |
| `skills/picture-book/SKILL.md` | The skill: a picture book from idea to finished pages |
| `claude/` | The plugin for Claude's directory, for printing a book you already have pictures for |

## Help

Questions and problems: open an issue here, or write to support@ataleforyou.com. [Terms](https://www.ataleforyou.com/terms) · [Privacy](https://www.ataleforyou.com/privacy-policy)

The files in this repository are under the MIT licence. The name, the logo and the pictures from the book are not.

A Tale for You is run by Hellström Group AB, Stockholm, Sweden.
