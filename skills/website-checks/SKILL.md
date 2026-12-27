---
name: website-checks
description: >-
  Run Red Center Studio website checks on one or more sites: AI search
  readiness, AI crawler access, domain and certificate health, DNS single
  points of failure, quantum readiness and Bubble error decoding. Use when
  the user asks to audit a site, asks whether ChatGPT or Claude can crawl it,
  asks about domain expiry, DNS or email records, or pastes a Bubble error.
---

# Website checks

## Instructions

Call the website-checks MCP tools in this order, using only the ones the request needs:

1. `geo_audit` for AI search readiness and structured data.
2. `ai_crawler_check` for robots.txt rules, firewall blocks and AI crawler access.
3. `domain_health` for domain expiry, DNS records and certificate status.
4. `spof_scan` for DNS and hosting single points of failure.
5. `quantum_readiness` for post quantum cryptography posture.
6. `decode_error` when the user pastes a Bubble error message.

Report the score the tool returned, then at most three fixes ranked by impact. Never invent a value the tool did not return; if a tool fails, say so and report the error text.

## Output

Start with a short table:

| Check | Result |
| --- | --- |
| AI search readiness | score and one line summary |
| AI crawler access | allowed or blocked, per crawler |
| Domain and certificate | expiry dates and status |
| DNS single points of failure | count and the worst one |

Then a ranked list of at most three fixes, each with the concrete change and the tool that reported it.
