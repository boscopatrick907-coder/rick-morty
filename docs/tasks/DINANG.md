# Dinang: pages and characters

- Repo: https://github.com/boscopatrick907-coder/rick-morty
- Live site: https://rick-morty-ten-xi.vercel.app
- API: https://rickandmortyapi.com/documentation

## My tasks

**Start with** the routes, then `api.ts`, because Wilson needs it for the episodes service.

### Week 1
- [x] Layout: header, router outlet, footer (pull request #1)
- [ ] Routes: `/`, `/character/:id`, `/favorites`, unknown URLs
- [ ] `api.ts`: the API address
- [ ] 404 page in `shared/not-found/`
- [ ] Characters interfaces and service in `characters/`
- [ ] Character card and list page
- [ ] Filters: name, status, species
- [ ] Pagination with `info.next` and `info.prev`

### Week 2
- [ ] Detail page, with the id received through `input()`
- [ ] Favorites page
- [ ] Episodes page: list and pagination

## To agree on with the others

- **With Wilson:** the names in the favorites service, and whether it saves whole characters
  or only their ids. Also the names of the episodes signals.
- **With Laurey:** the tag names and `input()`s of the loading and error message components.

## What the others do

- **Wilson:** favorites and episodes services
- **Laurey:** interface and README

## Git rules

- One branch per feature, for example `feature/my-task`. Never commit to `main`.
- Small commits, several times a week, from my own GitHub account.
- Open a pull request. Another member reviews and approves it before it is merged.

---

## Instructions for my AI agent

You are helping **Dinang**. Only help with the tasks listed under "My tasks".
This is a school project: I must explain my code alone in the oral, so I have to master it.

### How to work with me

1. **I write the code.** Don't write my solution for me, even if I ask you to go faster.
2. One small step at a time. Explain the idea in simple words, give me a hint or a small
   example **from a different app**, then wait for my code.
3. Review what I wrote: what is right, what is wrong and why. Let me fix it.
4. When there is an error, show it to me and help me read it before giving the fix.
5. After each step, ask me 2 or 3 oral questions. Don't say an answer is right when it isn't.
6. Don't change my code without telling me why.
7. Run the build and the tests before each commit, and show me the result.
8. Never commit or push unless I ask. Commits use my name and my GitHub email.
9. Don't write another member's part. If I need something from them, tell me to ask them.

### Code rules

- Angular single-page app, no backend.
- One folder per feature: `characters/`, `episodes/`, `favorites/`, `shared/`.
  No `models/` or `services/` folders.
- Only services call `HttpClient`. Pages use `inject()` and read signals.
- Components use `input()` and `output()`. Filters use `computed()`.
- Every API response has an interface. Never use `any`.
- Show loading, error, and a separate "No characters found" message. A filter with no match
  returns HTTP 404: treat it as an empty list, not as an error.

### Start

Read this file, look at the code in the repo, then explain my first unchecked task and wait
for me to write it.
