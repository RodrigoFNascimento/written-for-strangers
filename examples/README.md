# A guided tour of the model repository

A stranger opens your repository. They can't ask anyone a question. Could they run the
project, change something and get it merged?

Open-source projects have to answer yes, because most of their contributors are strangers.
[`01-model-repo`](01-model-repo) shows how, with a small API that shortens URLs. The API is
deliberately simple. What it demonstrates is everything *around* the code: files that answer a
contributor's questions before they ask, and checks that catch what they missed.

This tour follows one contributor, from opening the repository to getting a change merged.
The model repo's own [README](01-model-repo/README.md) isn't a tutorial on purpose: it's part
of the example, and looks the way a project's README should.

## 1. "What is this, and how do I run it?"

The [README](01-model-repo/README.md) answers in its first lines: one sentence on what the
project does, an example request and response, and two commands. Try them, with the
[.NET SDK](https://dotnet.microsoft.com/download) 10 or later:

```bash
cd 01-model-repo
dotnet test
dotnet run --project src/UrlShortener
```

In another terminal (Bash or PowerShell 7.3+):

```bash
curl -i -X POST http://localhost:5206/links -H "Content-Type: application/json" -d '{"url":"https://example.com"}'
```

You get a `201 Created` with a short URL. Open it and you're redirected. There's no database
and no secret to set up, so nothing stands between a newcomer and a running project.

**The test for your README:** can a new intern run the project on day one with nothing else?

## 2. "What do these words mean?"

Is it a *slug*, an *alias* or a *short code*? The [GLOSSARY](01-model-repo/GLOSSARY.md) picks
one, says what it means here, and points to where it appears in the code. It also lists the
words the project avoids, and why.

One wrong word can suggest a wrong design. The project never says "hash", because people would
expect the same URL to always get the same code, and it doesn't.

## 3. "Why is it done this way?"

Code shows what was decided, never why. An ADR (Architecture Decision Record) is a short file
that keeps the why of one decision: the context, the choice and what it costs.

[ADR 0001](01-model-repo/docs/adr/0001-short-code-generation.md) explains how short codes are
generated: at random. Counting up (1, 2, 3…) looks like an easy improvement, until you read
that anyone could then find other people's links by counting too. The ADR saves the next
person from proposing it again. ADRs are never deleted. A new decision gets a new ADR that
replaces the old one.

The rest of [`docs/`](01-model-repo/docs/README.md) has one short file per topic.

## 4. "How do I make a change?"

[CONTRIBUTING](01-model-repo/CONTRIBUTING.md) covers what people usually learn by getting it
wrong: when to open an issue first, how to name a branch, how big a pull request should be,
which docs to update, and what a reviewer's comments mean.

One rule is worth copying to any team: **if you had to investigate something, leave a doc
behind.** The next person shouldn't pay for the same investigation.

The templates in [`.github/`](01-model-repo/.github) ask the right questions at the right time:

- the [bug report form](01-model-repo/.github/ISSUE_TEMPLATE/bug_report.yml) requires steps to
  reproduce;
- the [pull request template](01-model-repo/.github/pull_request_template.md) asks what changed,
  why, and how to test it;
- [CODEOWNERS](01-model-repo/.github/CODEOWNERS) asks the right person for a review
  automatically.

## 5. "Did I forget anything?"

People forget, and reviewers get tired of repeating themselves. So the rules that a machine
can check are checked by one, on every pull request
([the workflow](01-model-repo/.github/workflows/ci.yml)):

| If you forget… | …this stops you |
|---|---|
| to document a public type | the build |
| to format the code | `dotnet format --verify-no-changes` |
| to describe an endpoint, a parameter or a field of the API | [a test](01-model-repo/tests/UrlShortener.Tests/OpenApiDocumentationTests.cs) |

The last one reads the API's generated documentation and fails when a description is missing:

```csharp
Assert.True(HasText(property.Value, "description"),
    $"{schema.Name}.{property.Name} has no [Description].");
```

**See it happen:** in `01-model-repo/src/UrlShortener/Links/Contracts.cs`, delete one
`[property: Description(...)]` and run `dotnet test`. The failure names the exact field. Put it
back when you finish.

Checks only protect `main` if they're required: in GitHub's settings, make the workflow a
required check, so a failing pull request can't be merged.

## 6. "What changed since last time?"

The [CHANGELOG](01-model-repo/CHANGELOG.md) lists what a user of the API would notice, by
version. It's written for people, so it says "redirects to the link's target URL, or returns
404", not "refactored the endpoint".

## 7. The stranger who's an AI agent

An AI agent arrives knowing nothing about your project, every time. It needs the same context
as everyone else, so [AGENTS.md](01-model-repo/AGENTS.md) mostly points to the files above and
adds the exact commands and the limits:

> Don't change `.github/workflows/` or `Directory.Build.props` to make a check pass. Fix the
> code instead.

[`copilot-instructions.md`](01-model-repo/.github/copilot-instructions.md) only links to
`AGENTS.md`. With one source, the two can't disagree.

## Where to start in your repository

You don't need all of this at once, and a small project may never need some of it. Start with
the question people ask you most:

- "How do I run this?" → a README
- "How do we do things here?" → CONTRIBUTING
- "Why is it like this?" → an ADR
- The same review comment, again → a check on every pull request

`01-model-repo` is self-contained, so you can copy the folder and adapt it.
