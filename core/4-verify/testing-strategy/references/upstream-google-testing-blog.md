# Google Testing Blog corpus notes

This is a maintainer reference for the language-agnostic testing guidance in
`core-verify-testing-strategy` and `core-verify-test-authoring`. It records the crawl and an
original synthesis. It does not republish the blog posts.

## Crawl record

- **Source:** [Google Testing Blog](https://testing.googleblog.com/)
- **Retrieved:** 2026-08-29
- **Enumeration:** the site's [XML sitemap](https://testing.googleblog.com/sitemap.xml)
- **Retrieval:** Blogger's JSON feed in three pages: [entries 1–150](https://testing.googleblog.com/feeds/posts/default?alt=json&start-index=1&max-results=150), [151–300](https://testing.googleblog.com/feeds/posts/default?alt=json&start-index=151&max-results=150), and [301–450](https://testing.googleblog.com/feeds/posts/default?alt=json&start-index=301&max-results=150)
- **Result:** 404 sitemap `<loc>` entries and 404 distinct feed entries. Every sitemap URL returned HTTP 200 when fetched, and the sitemap and feed URL/title sets matched with no missing, extra, or mismatched entries. The archive spans 2007–2026.
- **Method:** every feed entry's title, date, labels, URL, and post body was fetched and classified. Product announcements, conference notices, job posts, and tool-specific releases remain part of the count but were excluded from the generic practice synthesis.
- **Copyright handling:** this file stores metadata, links, and paraphrased themes only. The local skills are an original, language-agnostic synthesis; no blog post is treated as an open-content license.

## Primary classification

Each entry received one primary bucket for routing. Secondary themes overlap, so these counts
are an index of the archive, not a claim that a post has only one subject.

| Primary bucket | Entries | Destination |
|----------------|---------|-------------|
| Testing strategy and evidence | 52 | `core-verify-testing-strategy` |
| Test authoring and testability | 59 | `core-verify-test-authoring` |
| Reliability and failure diagnosis | 18 | testing skills, `core-operate-observability`, `core-operate-maintenance`, and CI |
| Test infrastructure and automation | 26 | `core-setup-ci-skeleton` and `core-setup-repo-and-tooling-bootstrap` |
| Code health and architecture | 65 | `core-foundations-code-style`, `core-build-architecture-in-practice`, and `core-build-apis-and-contracts` |
| Code review and collaboration | 10 | `core-verify-code-review`, planning, and documentation |
| Specialized quality | 40 | UI, performance, security, localization, mobile, AI/ML, and concurrency skills |
| Product, lifecycle, and testing organization | 24 | scoping, feedback, deployment, and launch skills |
| Archive/provenance only | 110 | no generic skill update |

## Themes carried into the skills

### Strategy

- Start with product claims, user impact, risk, and cost. Choose evidence that can expose the
  failure rather than applying a fixed test count.
- Balance test layers across speed, maintenance, resource use, reliability, and fidelity. Use
  component tests for fast feedback, boundary tests for wiring, and a small set of critical
  journeys for realistic behavior.
- Use coverage to locate gaps and follow trends. It cannot prove that assertions are meaningful
  or that the environment matches production. Mutation testing is a targeted way to probe whether
  tests detect plausible faults.
- Treat a flaky result as a broken signal. Investigate test data, setup and cleanup, the runner,
  the system under test, and the OS, hardware, network, or dependency environment.
- Keep the strategy connected to field feedback: defect trends, test efficacy, diagnostic time,
  runtime, and maintenance cost should change what is tested next.

### Test authoring

- Test behavior through public APIs or other public seams. Tests should be clear, complete,
  concise, and resilient to internal refactoring.
- Keep the cause next to the effect. Put the relevant input and action close to the assertion,
  and name tests with both the scenario and expected result.
- Use independent expected values and discriminating inputs. Non-default and distinct values
  expose ignored, swapped, or default-initialized data; tests should not recompute the subject's
  algorithm.
- Prefer state and user-visible results over interaction assertions. Assert only the interaction
  details that are part of correctness.
- Keep fixtures explicit and focused. Use small fakes or real boundaries when they provide more
  fidelity; use mocks at external boundaries and control time, randomness, and environment.
- Make test execution deterministic. Synchronize on observable completion instead of sleeping,
  isolate test data and order, and repair flakiness instead of hiding it with retries.

### Code and review hygiene that supports testing

- Small changes, clear context, readable names, simple control flow, domain-shaped interfaces,
  and behavior-preserving refactors make both code and tests easier to inspect.
- Separate preparatory refactoring from feature behavior when doing so makes the change easier to
  review and revert.
- Treat test failures as information. A useful failure says what was expected, what happened, and
  where the relevant behavior lives.

## Representative source map

The links below are the primary posts used to check each theme. The crawl itself covered all
404 entries; this map keeps the maintainer-facing synthesis inspectable without copying the
archive.

| Theme | Posts |
|-------|--------|
| Risk, cost, and layer choice | [Risk-Driven Testing](https://testing.googleblog.com/2014/05/testing-on-toilet-risk-driven-testing.html), [The Inquiry Method for Test Planning](https://testing.googleblog.com/2016/06/the-inquiry-method-for-test-planning.html), [Cost-Benefit Analysis of a Test](https://testing.googleblog.com/2008/03/cost-benefit-analysis-of-test.html), [How Much Testing is Enough?](https://testing.googleblog.com/2021/06/how-much-testing-is-enough.html), [SMURF: Beyond the Test Pyramid](https://testing.googleblog.com/2024/10/smurf-beyond-test-pyramid.html), [Just Say No to More End-to-End Tests](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html), [Fixing a Test Hourglass](https://testing.googleblog.com/2020/11/fixing-test-hourglass.html) |
| Coverage and test effectiveness | [Understanding Your Coverage Data](https://testing.googleblog.com/2008/03/tott-understanding-your-coverage-data.html), [Measuring Coverage at Google](https://testing.googleblog.com/2014/07/measuring-coverage-at-google.html), [Code Coverage Best Practices](https://testing.googleblog.com/2020/08/code-coverage-best-practices.html), [Mutation Testing](https://testing.googleblog.com/2021/04/mutation-testing.html), [Efficacy Presubmit](https://testing.googleblog.com/2018/09/efficacy-presubmit.html), [Post Release: Closing the Loop](https://testing.googleblog.com/2007/10/post-release-closing-loop_02.html) |
| Reliability and flakiness | [Where do our flaky tests come from?](https://testing.googleblog.com/2017/04/where-do-our-flaky-tests-come-from.html), [Test Flakiness: Part I](https://testing.googleblog.com/2020/12/test-flakiness-one-of-main-challenges.html), [Test Flakiness: Part II](https://testing.googleblog.com/2021/03/test-flakiness-one-of-main-challenges.html), [Minimizing Unreproducible Bugs](https://testing.googleblog.com/2014/02/minimizing-unreproducible-bugs.html), [Sleeping != Synchronization](https://testing.googleblog.com/2008/08/tott-sleeping-synchronization.html), [Time is Random](https://testing.googleblog.com/2008/04/tott-time-is-random.html) |
| Public behavior and assertions | [What Makes a Good Test?](https://testing.googleblog.com/2014/03/testing-on-toilet-what-makes-good-test.html), [Test Behaviors, Not Methods](https://testing.googleblog.com/2014/04/testing-on-toilet-test-behaviors-not.html), [Test Behavior, Not Implementation](https://testing.googleblog.com/2013/08/testing-on-toilet-test-behavior-not.html), [Prefer Testing Public APIs](https://testing.googleblog.com/2015/01/testing-on-toilet-prefer-testing-public.html), [Testing State vs. Testing Interactions](https://testing.googleblog.com/2013/03/testing-on-toilet-testing-state-vs.html), [Prefer Narrow Assertions](https://testing.googleblog.com/2024/04/prefer-narrow-assertions-in-unit-tests.html), [Test Failures Should Be Actionable](https://testing.googleblog.com/2024/05/test-failures-should-be-actionable.html) |
| Test names, data, and test logic | [Writing Descriptive Test Names](https://testing.googleblog.com/2014/10/testing-on-toilet-writing-descriptive.html), [Keep Cause and Effect Clear](https://testing.googleblog.com/2017/01/testing-on-toilet-keep-cause-and-effect.html), [Cleanly Create Test Data](https://testing.googleblog.com/2018/02/testing-on-toilet-cleanly-create-test.html), [Choosing Values for Robust Tests](https://testing.googleblog.com/2026/06/choosing-values-for-robust-tests.html), [Don't Put Logic in Tests](https://testing.googleblog.com/2014/07/testing-on-toilet-dont-put-logic-in.html), [Tests Too DRY? Make Them DAMP!](https://testing.googleblog.com/2019/12/testing-on-toilet-tests-too-dry-make.html), [Include Only Relevant Details In Tests](https://testing.googleblog.com/2023/10/include-only-relevant-details-in-tests.html) |
| Doubles, boundaries, and testability | [Increase Test Fidelity By Avoiding Mocks](https://testing.googleblog.com/2024/02/increase-test-fidelity-by-avoiding-mocks.html), [Don't Mock Types You Don't Own](https://testing.googleblog.com/2020/07/testing-on-toilet-dont-mock-types-you.html), [Don't Overuse Mocks](https://testing.googleblog.com/2013/05/testing-on-toilet-dont-overuse-mocks.html), [Fake Your Way to Better Tests](https://testing.googleblog.com/2013/06/testing-on-toilet-fake-your-way-to.html), [Guide to Writing Testable Code](https://testing.googleblog.com/2008/11/guide-to-writing-testable-code.html), [Construct with Collaborators, Call with Work](https://testing.googleblog.com/2026/05/construct-with-collaborators-call-with.html) |
| TDD and incremental feedback | [The Way of TDD](https://testing.googleblog.com/2026/03/the-way-of-tdd.html), [The Real Test Driven Development](https://testing.googleblog.com/2014/04/the-real-test-driven-development.html), [Test Driven Integration](https://testing.googleblog.com/2010/06/test-driven-integration.html), [Test Sizes](https://testing.googleblog.com/2010/12/test-sizes.html) |
| Review and code health | [Code Review Responses: Add Context When It Counts](https://testing.googleblog.com/2026/05/code-review-responses-add-context-when.html), [The Secret to Great Code Reviews](https://testing.googleblog.com/2023/10/the-secret-to-great-code-reviews.html), [Better Feedback Makes for Faster Reviews](https://testing.googleblog.com/2023/08/testing-on-toilet-presents.html), [In Praise of Small Pull Requests](https://testing.googleblog.com/2024/07/in-praise-of-small-pull-requests.html), [Prefactoring](https://testing.googleblog.com/2026/07/prefactoring-clear-way-for-your-new.html), [Reduce Nesting, Reduce Complexity](https://testing.googleblog.com/2017/06/code-health-reduce-nesting-reduce.html) |

# Citations

[1] [Google Testing Blog](https://testing.googleblog.com/)
[2] [Google Testing Blog sitemap](https://testing.googleblog.com/sitemap.xml)
[3] [Google Blogger posts feed](https://testing.googleblog.com/feeds/posts/default?alt=json&max-results=150)
