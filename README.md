# SocialMediaScraper — Social Media Data APIs

Public social-media profiles, video search, comments, available transcripts, ad-library data and GitHub repository data from [Social Media Scraper](https://socialmediascraper.org/mcp/).

## Install

```sh
gemini extensions install https://github.com/shisan12323/social-media-data-apis
```

Restart Gemini CLI, inspect `/extensions list`, then use `/mcp auth socialmediascraper` for website sign-in and consent when requested. The extension connects directly to the hosted Streamable HTTP MCP at `https://socialmediascraper.org/mcp`; it installs no local server binary or hooks.

## Qwen Code compatibility

Qwen Code officially supports installing Gemini-format extension repositories:

```sh
qwen extensions install https://github.com/shisan12323/social-media-data-apis
```

This uses the same public package and hosted service. It is not a separate Qwen marketplace listing. CI checks installation/conversion using released Qwen Code; interactive account authorization and paid retrieval remain separate checks.

## CodeBuddy community plugin

In CodeBuddy Code, add the public repository marketplace and install its plugin:

```text
/plugin marketplace add shisan12323/social-media-data-apis
/plugin install social-media-data-apis@socialmediascraper-apis
```

Restart or use `/reload-plugins`, then complete the hosted MCP's website OAuth when requested. This distributes the same eight skills and production MCP endpoint. No hooks, local executables, stored credentials or automatic tool approvals are included. The community marketplace package has passed installation/listing checks with released CodeBuddy Code 2.188.0 in CI; interactive OAuth, conversation and paid retrieval in CodeBuddy remain separate checks. Official curated marketplace inclusion has not been observed.

## Kiro MCP configuration

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=Social%20Media%20Data%20APIs&config=%7B%22url%22%3A%22https%3A%2F%2Fsocialmediascraper.org%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

This opens Kiro with the production MCP URL pre-filled. Review the configuration and complete website OAuth. No tools are auto-approved. The repository contains integration configuration and skills, not the proprietary hosted backend. Kiro client conversation testing and Kiro registry acceptance have not been verified.

## API workflows

- YouTube Search & Channel APIs
- TikTok Profile & Search APIs
- Instagram Profile & Posts APIs
- Reddit Search & Comments APIs
- Social Media Comments API
- Video Transcript API
- Ad Library Search API
- GitHub Repository & User APIs

The eight bundled skills use the server's six general MCP tools: search_operations, get_operation, query, get_usage, get_limits and get_request. Read exact input fields and the current USD quote before retrieval. Retrieved content varies by source and may be unavailable.

## Account and billing

A Social Media Scraper account and OAuth consent are required. Queries consume the user's existing prepaid website balance; each new page is a separate request. The extension itself is MIT-licensed with no installation fee. API retrieval is paid. Purchase balance only on the website; the extension cannot initiate checkout or purchase credit.

No service password, API key, OAuth token, private customer data, or backend source code is included. Public-only scope does not allow reading private messages or modifying social accounts. Social platform names describe data sources and do not imply endorsement.

## Validation limits

CI verifies extension packaging and installation/listing with the released Gemini CLI. Service protocol discovery and exact-input quote checks are separate from Gemini interactive testing. No fresh paid retrieval or Gemini conversational end-to-end result is claimed. Upstream capacity can block live retrieval; report actual errors without fabricating results.

Gallery indexing is handled by Gemini CLI's daily crawler after the repository has the gemini-cli-extension topic. Publication of this repository does not prove gallery inclusion.

[Setup and support](https://socialmediascraper.org/mcp/#setup) | [Privacy](https://socialmediascraper.org/privacy/) | [Terms](https://socialmediascraper.org/terms/)
