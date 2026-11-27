# Saving docs (`--save`)

Read only when `--save` is passed. The saved file is a local cache of third-party docs, not project documentation.

1. Resolve the library ID first; never write a file from an unresolved name.
2. Target, from the project root: `.claude/output/docs/<library>-<topic>.md`, kebab-case (same path in Codex). Create the folder if needed: `mkdir -p .claude/output/docs`.

   | Invocation | File |
   |---|---|
   | `find-docs react useEffect --save` | `.claude/output/docs/react-useeffect.md` |
   | `find-docs nextjs app router --save` | `.claude/output/docs/nextjs-app-router.md` |

3. `.claude/output/` not git-ignored: tell the user before writing.
4. File already there: read it, update it, keep any section the user added; never overwrite blindly.
5. Write this structure:

   ```markdown
   # {Library} — {Topic}

   > Source: Context7 `{libraryId}` · version {version or "latest indexed"} · fetched {YYYY-MM-DD}

   ## Overview
   ## Usage
   ## API reference
   ## Examples
   ```

6. Content comes only from what Context7 returned, working code examples and API reference included. A section the source does not cover says "Not covered by the source"; never fill it from memory.
7. Check: the file exists, its source line names the library ID, and every code block came from the fetched docs.
