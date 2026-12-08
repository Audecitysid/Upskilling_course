# Chapter 13b Assessment: Reference-Domain Briefing — AI for Test Automation

> Quiz ⏱ 15 min · pass mark 9/10 · answers at the end

## Part 1: Quiz

### Q1.
What is a *Scenario Outline* with an *Examples* table used for in Gherkin?

- A) Grouping several feature files into one suite
- B) Declaring the regular expressions for step definitions
- C) Running one scenario template many times, once per data row
- D) Marking a scenario as skipped

### Q2.
What is a *step definition*?

- A) A code function matched, usually by a regular expression, to a plain-language Gherkin step
- B) One row of data in an Examples table
- C) A locator stored in a page object
- D) The title line of a feature file

### Q3.
A static step-binding check finds that the step `When I send a POST to /orders` matches **two** step-definition patterns. What does this mean?

- A) Nothing; the first match is always used, so it is fine
- B) A problem: every step must match exactly one definition, so this step is ambiguous
- C) The project will certainly fail to compile
- D) The step is automatically reclassified as a `Then` step

### Q4.
Which locator is most likely to survive a redesign of the page layout?

- A) `/html/body/div[3]/div[2]/form/button[1]`
- B) `.btn.btn-primary:nth-child(2)`
- C) The visible text `"Click here"`
- D) `[data-testid="login-submit"]`

### Q5.
What does a *page object* contain?

- A) The locators and actions for one web page
- B) The spreadsheet of manual test cases
- C) The project's build file
- D) The results of the last test run

### Q6.
An API test sends a request (method, path, headers, body). What does it typically assert on?

- A) DOM elements and CSS classes
- B) The response's status code, fields and headers
- C) The Gherkin keywords used in the scenario
- D) The locators of the page under test

### Q7.
A generated test project compiles successfully. What does that prove?

- A) The tests check the right behaviour
- B) The tests will pass when run
- C) The syntax, types and references in the code are valid
- D) The API under test is reachable

### Q8.
In the static step-binding verifier (ALG08), `ok` requires `total > 0` in addition to zero unmatched steps. Why?

- A) It makes the verifier run faster
- B) Regular expressions cannot compile when there are no steps
- C) It only avoids a division-by-zero error in the coverage figure
- D) An empty output is not a pass

### Q9.
Read this scenario:

```gherkin
Scenario: Successful login
  Given I am on the login page
  When I submit valid credentials
  Then I see the dashboard
```

Which line expresses the expected result (the assertion)?

- A) `Then I see the dashboard`
- B) `When I submit valid credentials`
- C) `Given I am on the login page`
- D) `Scenario: Successful login`

### Q10.
A manual test case says: *"Steps: 1. Open the home page. 2. Click 'Signup / Login'. Expected: 'New User Signup!' is visible."* Which part would most naturally become a page-object **action method**?

- A) The expected text "New User Signup!"
- B) "Click 'Signup / Login'"
- C) The test case number
- D) The test case title

## Part 2: Coding Word Problems

### P1. Feature File Parser
**Difficulty:** Medium
Part D's pipelines read and write `.feature` files. You don't need Cucumber to understand them: a small Python parser is enough. Build one that turns a feature file into a flat list of concrete scenarios, expanding Scenario Outlines with their Examples rows.

**Requirements**
1. Write `parse_feature(text: str) -> dict` returning `{"feature": <name>, "scenarios": [ {"name": ..., "steps": [(keyword, text), ...]} ]}`.
2. Recognise lines starting (after indentation) with `Feature:`, `Scenario:`, `Scenario Outline:`, `Examples:`, and the step keywords `Given`, `When`, `Then`, `And`, `But`. Ignore blank lines and lines starting with `#`.
3. Resolve `And`/`But` to the keyword of the previous step in the same scenario (so `And` after `Given` becomes `Given`).
4. For a Scenario Outline, read the Examples table (`| a | b |` rows; first row is the header). Produce one scenario per data row, named `"<outline name> [<row number starting at 1>]"`, with every `<placeholder>` in the steps replaced by that row's value.
5. Raise `ValueError` with a line number if a step appears before any scenario, if an Examples row has the wrong number of cells, or if a step uses a placeholder that is not a column in its Examples table.

**Example**
```python
text = """
Feature: Login
  Scenario Outline: Login attempt
    Given I am on the login page
    When I log in as "<user>" with "<password>"
    Then I see "<message>"
    And the URL contains "<path>"
    Examples:
      | user  | password | message       | path       |
      | alice | right    | Welcome       | /dashboard |
      | bob   | wrong    | Invalid login | /login     |
"""
result = parse_feature(text)
result["scenarios"][1]
# {'name': 'Login attempt [2]',
#  'steps': [('Given', 'I am on the login page'),
#            ('When', 'I log in as "bob" with "wrong"'),
#            ('Then', 'I see "Invalid login"'),
#            ('Then', 'the URL contains "/login"')]}
```

**Constraints / hints**
- Plain Python and `re` only. No Java and no Cucumber library.
- Strip each table cell; split on `|` and drop the empty first/last pieces.
- Ignore tags (`@smoke`), doc strings and data tables attached to steps; they are out of scope.
- Test with a plain Scenario, an Outline with two rows, and each error case.

### P2. Locator Stability Ranker
**Difficulty:** Easy
A page-object generator proposes several candidate locators for each element. You want a deterministic ranking so the most stable locator is chosen, with the reasoning visible to reviewers.

**Requirements**
1. Write `score_locator(kind: str, value: str) -> tuple[int, list[str]]` returning a score from 0 to 100 and a list of reasons.
2. Base scores by `kind`: `test_id` 95, `id` 85, `name` 75, `css` 60, `link_text` 50, `xpath` 40.
3. Penalties (each adds a reason): an id or name that looks auto-generated (contains 4+ consecutive digits, or matches `^(ember|ext-gen|ctl)\d`) → −40; CSS containing `:nth-child` or `:nth-of-type` → −20; an XPath that starts with `/html` (absolute) → −30; an XPath containing positional indexes like `[3]` → −10 per index (max −30); any value longer than 80 characters → −10.
4. Clamp the score to 0–100.
5. Write `rank_locators(candidates: list[tuple[str, str]]) -> list[dict]` returning candidates sorted by score descending, then by `kind` order above as a tie-breaker, each as `{"kind", "value", "score", "reasons"}`.

**Example**
```python
rank_locators([
    ("xpath", "/html/body/div[3]/form/button[1]"),
    ("id", "ctl00_submit"),
    ("test_id", "login-submit"),
    ("css", "form > button:nth-child(2)"),
])
# scores: test_id 95, css 40, id 45, xpath 0 (40 - 30 absolute - 20 for two indexes)
# order:  test_id (95), id (45), css (40), xpath (0)
```

**Constraints / hints**
- Use `re` for the patterns; keep every threshold as a named constant.
- The reasons list should be human-readable, e.g. `"absolute xpath (-30)"`.
- No browser is needed; this is pure string analysis.

## Part 3: Book-Inspired Exercises

### E1. From Script to Specification
**Inspired by:** Gojko Adzic, *Specification by Example*, Chapter 8 "Refining the specification"
Here is an imperative scenario: *Given I open "https://shop.example/login", When I type "alice" into the field with id "u", And I type "pw1" into the field with id "p", And I click the button with id "b1", Then the element with id "msg" contains "Welcome"*. Rewrite it as a short, declarative scenario that describes behaviour rather than clicks. Then list which details moved into the page object and which into test data, and explain why the declarative version is easier for a step-binding verifier and a reviewer to check.

### E2. A Ubiquitous Language for Steps
**Inspired by:** Eric Evans, *Domain-Driven Design*, Chapter 2 "Communication and the Use of Language"
A generated suite contains the steps "I log in", "I sign in", "I authenticate as a user" and "the user logs on". Explain what goes wrong when each phrasing needs its own step definition. Propose one canonical phrase per action for login, logout and search, and describe a deterministic check that flags non-canonical phrasings before code generation.

### E3. What "It Compiles" Does Not Prove
**Inspired by:** Titus Winters, Tom Manshreck and Hyrum Wright, *Software Engineering at Google*, Chapter 11 "Testing Overview"
List four ways a generated test project can compile cleanly and still be useless (for example, a test with no assertions). For each, name a cheap, static check that would catch it without executing the tests against a real system, and say whether it belongs before or after the compile step.

## Answer Key

### Quiz answers
| Q | Answer | Explanation |
|---|---|---|
| 1 | C | A Scenario Outline plus Examples runs one scenario with many data rows (Topic 13b.2). |
| 2 | A | Each Gherkin step is matched, usually by a regex, to a code function: the step definition (Topic 13b.3). |
| 3 | B | Every step must match exactly one definition; two matches is ambiguous (Cucumber raises an ambiguity error at runtime; ALG08's extension exercise reports it statically). |
| 4 | D | Test ids are stable; long or positional XPath/CSS and visible text break when layout or copy changes (Topic 13b.4). |
| 5 | A | A page object is a class per page holding locators and actions (Topic 13b.4). |
| 6 | B | API tests assert on the response: status code, fields and headers (Topic 13b.5). |
| 7 | C | Compilation proves syntax, types and references; it does not prove the tests check the right things (Topic 13b.6). |
| 8 | D | ALG08 states that an empty output is not a pass, so zero steps must not yield `ok = true`. |
| 9 | A | `Then` steps express the expected outcome; `Given` sets context and `When` is the action. |
| 10 | B | A user interaction such as clicking a link becomes an action method like `clickSignupLogin()`; the expected text becomes an assertion. |

### P1 solution
```pseudocode
STEP_KW = [Given, When, Then, And, But]

function parse_feature(text):
    feature = None; scenarios_raw = []; scenarios = []; current = None; in_examples = False
    for line_no, raw in enumerate(lines(text), start=1):
        line = strip(raw)
        if line == "" or line starts with "#": continue
        if line starts with "Feature:": feature = after_colon(line)
        elif line starts with "Scenario Outline:":
            current = {name, steps: [], outline: True, header: None, rows: []}; scenarios_raw.append(current); in_examples = False
        elif line starts with "Scenario:":
            current = {name, steps: [], outline: False}; scenarios_raw.append(current); in_examples = False
        elif line starts with "Examples:": in_examples = True
        elif line starts with "|" and in_examples:
            cells = [strip(c) for c in split(line, "|")[1:-1]]
            if current.header is None: current.header = cells
            elif len(cells) != len(current.header): raise ValueError(line_no)
            else: current.rows.append(cells)
        elif first word of line in STEP_KW:
            if current is None: raise ValueError(line_no)
            kw, rest = split_first_word(line)
            if kw in (And, But): kw = keyword of last step in current (Given if none)
            current.steps.append((kw, rest, line_no))
    for sc in scenarios_raw:
        if not sc.outline: emit {name, steps without line_no}
        else:
            for i, row in enumerate(sc.rows, start=1):
                values = dict(zip(sc.header, row))
                steps = []
                for (kw, text, ln) in sc.steps:
                    for ph in findall("<([^>]+)>", text):
                        if ph not in values: raise ValueError(ln)
                    steps.append((kw, replace each <ph> with values[ph]))
                emit {name: sc.name + " [" + i + "]", steps}
    return {feature, scenarios}
```
**Edge cases:** an Outline with a header but no data rows (yields zero scenarios; consider a warning); `And` as the first step; values containing `<` characters; a new Scenario after Examples must reset `in_examples`. **Common mistakes:** resolving `And` to the literal keyword "And"; forgetting to strip cells; checking placeholders only on the first row; numbering rows from 0.

### P2 solution
```pseudocode
BASE = {test_id: 95, id: 85, name: 75, css: 60, link_text: 50, xpath: 40}
KIND_ORDER = [test_id, id, name, css, link_text, xpath]

function score_locator(kind, value):
    score = BASE[kind]; reasons = []
    if kind in {id, name} and (search("\d{4,}", value) or match("^(ember|ext-gen|ctl)\d", value)):
        score -= 40; reasons.append("auto-generated id (-40)")
    if kind == css and (":nth-child" in value or ":nth-of-type" in value):
        score -= 20; reasons.append("positional css (-20)")
    if kind == xpath:
        if value starts with "/html": score -= 30; reasons.append("absolute xpath (-30)")
        n = count(findall("\[\d+\]", value))
        if n > 0: p = min(10 * n, 30); score -= p; reasons.append("positional indexes (-p)")
    if len(value) > 80: score -= 10; reasons.append("long value (-10)")
    return clamp(score, 0, 100), reasons

function rank_locators(candidates):
    rows = [{kind, value, score, reasons} for (kind, value) in candidates, using score_locator]
    return sort(rows, key = (-score, index of kind in KIND_ORDER))
```
**Edge cases:** an unknown `kind` (raise or give 0 with a reason); a score that goes negative (clamp); ties between equal scores. **Common mistakes:** treating `ctl00_submit` as stable because it is an `id`; applying the index penalty without its cap; sorting ascending.

### E1 solution
A declarative version: *Given a registered user "alice", When she logs in with valid credentials, Then she sees the welcome message.* The URL, element ids (`u`, `p`, `b1`, `msg`) and click sequence move into a `LoginPage` page object (`open()`, `login(user, pw)`, `welcome_text()`); "alice"/"pw1" move into test data or an Examples table. Fewer, more stable step phrasings mean fewer step-definition patterns to bind, so binding checks are simpler and less likely to be ambiguous, and a reviewer can judge intent instead of decoding element ids.

### E2 solution
Each phrasing needs its own regex, so the step-definition layer grows, duplicates logic and becomes ambiguous or unmatched as phrasings drift; reviewers can't tell whether "sign in" and "log on" mean the same thing. Canonical phrases, e.g., `I log in as "<user>"`, `I log out`, `I search for "<term>"`. Deterministic check: keep a synonym table (sign in, log on, authenticate → log in) and, before generation, scan every step; flag any step containing a synonym but not the canonical phrase, and fail if more than one definition would match (as in ALG08's ambiguity extension).

### E3 solution
(1) A test with no assertions → static scan that every scenario has at least one `Then` step bound to an assertion; before compile. (2) Steps that bind to no definition → step-binding verifier (ALG08); before compile, since unmatched steps only fail at runtime. (3) All cases quarantined, so the normal features are empty → count scenarios outside the quarantine file and require > 0 (CN09); after authoring, before packaging. (4) Placeholder values such as blank endpoints or `TODO` in request paths → literal/slot validation (ALG05 content checks); before compile. Each is cheap and deterministic, and none requires running tests against a real system.
