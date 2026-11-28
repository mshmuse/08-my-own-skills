# Install and Verify Libraries

## Agree the list first

- Confirm the full list of repos or files with the user before you start downloading anything.

- Agree where the library will live in the workspace and write down how many items you expect.

- Split a large list into small batches so one failure does not hide the rest.

## Install each item

- Download or clone one batch at a time into the agreed folder.

- Check the result of each download right away instead of waiting until the end.

- Retry a failed download once after a short wait and move on to the next item if it still fails.

## Verify before you report

- Read each installed folder with `muse.read` and confirm it holds the expected contents such as a README or lessons.

- Run a quick harmless check on any tool or script the library includes and confirm it starts or returns a sample result.

- Count the items that passed the check against the expected count and keep the ones that failed on a separate list.

## Report honestly

- Tell the user only the items you verified and give the verified count out of the expected count.

- Disclose any failure at once with what failed and what you will do next.

- Describe work that is still downloading as in progress and never as finished.

- Offer the next step only after the verified list is complete.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [GitHub](https://github.com/) for finding a repository and confirming its contents before you install it. Carry the repository link into the download step and verify the same contents on disk after the download.

## Alternatives for better results

- Ask the user to confirm the scope when the list is large so you install the most useful items first.

- Keep a short index file in the library folder that lists each item and where it lives so later teaching can find it fast.

- Teach from the installed library in short sessions instead of opening every topic at once.
