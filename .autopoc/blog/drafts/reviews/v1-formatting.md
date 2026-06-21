# Formatting Review -- v1

## Scores
| Dimension | Raw (1-10) | Weight | Weighted |
|---|---|---|---|
| Heading hierarchy | 9 | 1x | 9 |
| Code formatting | 5 | 1x | 5 |
| CTA placement | 5 | 2x | 10 |
| SEO readiness | 7 | 1x | 7 |
| Link strategy | 4 | 1x | 4 |
| Editorial compliance | 6 | 2x | 12 |
| Brand standards | 7 | 1x | 7 |
| Word count | 8 | 1x | 8 |
| **Total** | | | **62 / 100 -> 6.2** |

## Line-Level Feedback

### Code formatting
- **Location**: Throughout (lines 9, 43, 44, 51, 52, 61, 62, 65, 99, 101, 103)
- **Issue**: Inline backticks used extensively: `@clack/prompts`, `--version`, `backoffLimit`, `activeDeadlineSeconds`, `job`, `init`, `Dockerfile.ubi`, etc. The rubric specifies no backticks in final output.
- **Suggestion**: Replace inline backticks with monospace formatting appropriate for the publishing platform, or remove them where the context makes the technical term clear without special formatting.

### CTA placement
- **Location**: Only in "Try it yourself" (final section)
- **Issue**: The rubric requires CTA placement near top + mid-article + closing. Currently the only CTA is at the end.
- **Suggestion**: Add a brief early CTA after the "Why MCP matters" section (e.g., "Want to try deploying MCP tooling on your cluster? Jump to the reproduction steps below, or read on for the full walkthrough."). Add a mid-article link to Red Hat OpenShift AI product page in the deployment section.

### SEO readiness
- **Location**: Title (line 1)
- **Issue**: Title is 66 characters ("Deploying ClariLayer's MCP Context Layer on OpenShift: A PoC Walkthrough"), slightly over the 50-60 char target.
- **Suggestion**: Shorten to: "Deploying ClariLayer's MCP layer on OpenShift" (46 chars) or "MCP context tooling on OpenShift: a ClariLayer PoC" (51 chars).

### Link strategy
- **Location**: "Try it yourself" section (lines 111-114)
- **Issue**: All 4 links point to GitHub. Zero links to redhat.com. The rubric requires internal links to redhat.com and no competitor links (GitHub is not a competitor, but the absence of Red Hat links is a gap).
- **Suggestion**: Link "OpenShift" to the Red Hat OpenShift product page on first meaningful mention. Link "UBI9" to the Red Hat UBI documentation. Link "Red Hat AI's strategy area" in line 13 to a relevant redhat.com page. Add a link to the OpenShift AI product page in the deployment section.

### Editorial compliance
- **Location**: Opening paragraph (line 3)
- **Issue**: "MCP" used without expansion on first use. First mention is "Model Context Protocol (MCP)" in line 13, but "MCP" appears earlier in line 3. Similarly, "UBI" is never expanded (should be "Universal Base Image" on first use). "CLI" is never expanded.
- **Suggestion**: Expand "MCP" on first use in line 3: "...a persistent context layer delivered over the Model Context Protocol (MCP)." Expand "UBI" on first use: "...the UBI (Universal Base Image) 9 Node.js 22 base image." Expand "CLI" on first use.

### Editorial compliance
- **Location**: Line 13
- **Issue**: "Red Hat AI's strategy area for Agentic AI" -- verify this is the official product/program name. "Agentic AI" as a capitalized term should match official usage.
- **Suggestion**: Verify against the official Red Hat product naming guide. Consider "Red Hat's agentic AI strategy" (lowercase) if "Agentic AI" is not an official product name.

## Editorial Compliance Checklist
- [x] Sentence case headings
- [x] Oxford commas (present where applicable)
- [ ] No backticks (FAIL -- extensive inline backtick usage)
- [x] Full product name on first mention (partially -- "OpenShift" and "OpenShift AI" correct)
- [ ] Acronyms expanded on first use (FAIL -- MCP, UBI, CLI not expanded at first use)
- [x] Contractions used
- [x] No H1 in body
- [ ] Internal links to redhat.com (FAIL -- zero redhat.com links)
- [x] Word count in range (~850 words)
- [ ] CTA near top, mid, and closing (FAIL -- only at closing)

## Summary
The most important formatting change: add redhat.com links (OpenShift AI product page, UBI docs) and expand acronyms (MCP, UBI, CLI) on first use. These are the highest-impact editorial compliance fixes and address the two lowest-scoring dimensions.
