# Portfolio
This portfolio is where contains my personal projects accessible on the internet.

## Organization Model
For this project I decided to use *Git Submodules* to organize my work, with something I invented I like to call **Recursive Repository**, where the Macro-Repository *(this repository)* stores submodules, that points to actual repositories where's code is stored. In this way, is possible to manage the entire project in one place.

The Macro-Repository creates an unified access to the project, having the Monorepo's advantages with the separate repositories benefits. Host providers can use this access to clone the project and deploy onto the internet. Separate repository deployment is still avaliable for every case.

Each Submodule has all resources avaliable from an individual repository, like worktrees, branches, actions, secrets, variables, commit logs, etc. That's because Submodules are repositories pointed within another repository. Workflows can have an important space on each repository since there's not limit restrictions.

A repository can have an infinite sets of submodules that scales indefinitely, thus, recursively ending up in the Macro-Repository in one place. This rule applies to both Repositories and Macro-Repository.

> [!warning]
> The organization description above does not represents the full picture, and still on the making.

## Built with the Following
### Portfolio-Client
- Vite Framework
- React
- TypeScript
- TypeScript XML
- CSS3
- Bun

### Portfolio-Server
- Hono Framework
- TypeScript
- Bun
- Cloudflare Wrangler

### Host Provider
- Cloudflare Workers

## Give a Support ⭐️
If you like the project, support with a ⭐️, it is very appreciated :)

***Thank you for read this!***
