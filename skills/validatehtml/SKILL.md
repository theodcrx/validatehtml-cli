---
name: validatehtml
description: Validate HTML, CSS, JSON, XML and WCAG accessibility with ValidateHTML before calling front-end work done. Use after writing or editing markup, styles or data files, when a page renders wrong, before a deploy, or when the user asks about valid HTML or accessibility. Works through the validatehtml MCP server when it is connected, otherwise through `npx validatehtml`.
---

# ValidateHTML

Checks code against the specs (WHATWG HTML, CSS, JSON, XML) and common WCAG
failures. Errors are spec violations. Warnings are best practices. Modern valid
code (CSS nesting, custom elements, `srcset` without `src`) stays clean.

## When to use it

- After you create or change an `.html`, `.css`, `.json`, `.xml` or `.svg` file,
  or a component that renders HTML, before telling the user the work is done.
- When a page renders or behaves wrongly and the markup could be the cause
  (unclosed tags, duplicate ids, elements in the wrong place).
- Before a deploy, on the running dev server (`http://localhost:...`).
- When the user asks whether code is valid or accessible.

Do not run it on every keystroke. Once per finished change is enough.

## How to call it

**If the `validatehtml` MCP tools are available**, use them:

| Situation | Tool |
| --- | --- |
| Code you just wrote, held in the conversation | `validate_code` with `language`: `html`, `css`, `json`, `xml` or `accessibility` |
| A file on disk | `validate_file` with `path` (reads the file itself, keeps it out of the context; `language` defaults to the extension) |
| A page served by a dev server or a live URL | `validate_url` with `url`, `language` `html`, `css` or `accessibility` |
| Every check on one deployed page (meta tags, Open Graph, page weight) | `audit_page` (needs `VALIDATEHTML_API_KEY`) |
| The user wants a whole site checked | `site_scan_link`, then give the user the link |

**Otherwise use the CLI** (Node 18 or later, no install, no key):

```bash
npx -y validatehtml path/to/page.html
npx -y validatehtml http://localhost:3000 --type accessibility
npx -y validatehtml styles.css --format json
```

Exit code `0` passed, `1` failed, `2` could not run. `--format json` gives
machine-readable findings. `--fail-on warning` makes warnings fail too.

To set up the MCP server for the user, in Claude Code:
`claude mcp add validatehtml -- npx -y validatehtml mcp`

## Reading the result

1. Fix every **error**. Each one breaks the spec, so fix the markup, not the
   check.
2. Validate again. Stop when there are zero errors.
3. Report **warnings** to the user, briefly. Fix one only when the fix is
   clearly better code. Never rewrite working code just to silence a warning.
4. Never "fix" valid modern code to suit an older validator's habits. If
   ValidateHTML accepts it, it is valid.
5. For framework output (Next.js, Astro, Vue), validate the rendered page with
   `validate_url` on the dev server. Source templates are not HTML yet.

## Accessibility: what to say and what not to say

Automated checks find a real part of accessibility failures, not all of them
(keyboard flow, focus order, reading order, meaningful alt text need a human).
After an accessibility pass, say "no automated accessibility issues found",
never "the page is accessible" or "WCAG compliant".

## What leaves the machine

The code, file or page you check is sent to validatehtml.com, checked in memory
and not stored. Pages on `localhost` are read locally, then sent the same way.
Only `.html`, `.htm`, `.css`, `.json`, `.xml` and `.svg` files up to 1 MB are
read. Do not send files that hold secrets (`.env`, keys, credentials); the CLI
refuses other extensions anyway. Each call records the tool name and package
version, never the content.

Source and licence: https://github.com/theodcrx/validatehtml-cli (MIT).
