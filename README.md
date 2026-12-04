# Dion Leurink · .NET Software Engineer, Automation & AI Developer Tooling

I build the systems that run a business: back-end services, integrations, and internal automation in **C# / .NET**.
Today I'm a software engineer at [Online Plastics Group](https://onlineplasticsgroup.com/en/team/dion-leurink/), where I develop our internal business-intelligence and automation platform.
Before that I spent three years in industrial automation, writing WPF HMIs for assembly lines.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-dionleurink-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dionleurink/)
[![NuGet](https://img.shields.io/badge/NuGet-sommmen-004880?logo=nuget&logoColor=white)](https://www.nuget.org/profiles/sommmen)
[![Company](https://img.shields.io/badge/Online_Plastics_Group-team-2E7D32)](https://onlineplasticsgroup.com/en/team/dion-leurink/)

**Currently:** building tools that give AI coding agents safe, structured access to real .NET applications through MCP servers, CLIs, and agent skills.

## Featured projects

| Project | What it does | Proof |
| --- | --- | --- |
| [**dotnet-efcore-mcp**](https://github.com/sommmen/dotnet-efcore-mcp) | MCP server and CLI that let an AI agent explore and query an **existing, compiled** EF Core app's database. It loads the assembly in an isolated `AssemblyLoadContext`, reflects the model, and runs LINQ read-only by default. You don't change any app code. | [![NuGet](https://img.shields.io/nuget/dt/DotnetEfCoreMcp.Server?label=downloads&logo=nuget)](https://www.nuget.org/packages/DotnetEfCoreMcp.Server) `dnx` · `npx` · .NET tool |
| [**Lightr**](https://github.com/sommmen/lightr) | Typed C# client with DI integration for [lightr.nl](https://lightr.nl/), an API for sending handwritten cards. | [![NuGet](https://img.shields.io/nuget/dt/Lightr?label=downloads&logo=nuget)](https://www.nuget.org/packages/Lightr) [![CI](https://github.com/sommmen/lightr/actions/workflows/build-ci.yml/badge.svg)](https://github.com/sommmen/lightr/actions/workflows/build-ci.yml) |
| [**.NET Agent Surface**](https://github.com/sommmen/dotnet-agent-surface) | Annotate an operation once and generate an **MCP server, a CLI, and `SKILL.md` docs** from one `OperationCatalog`, so the three never drift apart. | Preview, tested public API |
| [**Sanare**](https://github.com/sommmen/Sanare) | Schema-driven .NET scraping on the Microsoft Agent Framework. An agent writes a Playwright scraper once and commits it, and later runs replay the script without the LLM. | Unit and integration suites |

## Open source contributions

29 merged upstream PRs and 200+ issues filed across 60+ .NET and tooling repositories, including:

- **[renovatebot/renovate](https://github.com/renovatebot/renovate/pulls?q=is%3Apr+author%3Asommmen+is%3Amerged):** 11 monorepo presets (NSwag, FusionCache, CAP, SlackNet, Taiga UI and more)
- **[serilog-contrib/serilog-ui](https://github.com/serilog-contrib/serilog-ui/pulls?q=is%3Apr+author%3Asommmen+is%3Amerged):** multi-table log support, a move from Newtonsoft.Json to System.Text.Json, and the .NET 7 upgrade
- **[StringEpsilon/PhpSerializerNET](https://github.com/StringEpsilon/PhpSerializerNET/pulls?q=is%3Apr+author%3Asommmen+is%3Amerged):** thread safety, enum `PhpProperty` support, and non-generic deserialization
- **Also merged in** [MollieApi](https://github.com/Viincenttt/MollieApi), [octokit/webhooks.net](https://github.com/octokit/webhooks.net), [commercetools .NET SDK](https://github.com/commercetools/commercetools-dotnet-core-sdk-v2), and [serilog-sinks-mssqlserver](https://github.com/serilog-mssql/serilog-sinks-mssqlserver)

## Stack

| Area | Tools I use in production |
| --- | --- |
| **Languages** | C#, TypeScript, SQL |
| **Back end** | ASP.NET Core, EF Core, Hangfire, Serilog |
| **Front end** | Angular |
| **Delivery** | GitHub Actions, Renovate, Nerdbank.GitVersioning, NuGet packaging |
| **AI tooling** | Model Context Protocol, Microsoft Agent Framework, Playwright |

## Ask me about

EF Core internals, building packable NuGet libraries, keeping dependencies up to date with Renovate automerge, and getting AI agents to do reliable work in real codebases.
