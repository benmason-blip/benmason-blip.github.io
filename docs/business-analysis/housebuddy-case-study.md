# HouseBuddy knowledge base case study

*HouseBuddy Analytics is a fictional company. Its names, people, and numbers are all invented.*

HouseBuddy Analytics' support agents and customers aren't able to find articles that answer their questions, which leads to about 300 support cases per month. As the business analyst, I reviewed the issues users and support agents were having when searching for articles, traced them to the lack of a shared standard for creating and labeling articles, and wrote the requirements and user stories that define what needs to change. This case study covers how HouseBuddy can organize and label its articles to improve search results and reduce customer calls.

## The problem

Support agents and customers can't find the right help article to use. Only 41% of help center searches succeed. As a result, customers contact support instead, which leads to about 300 support cases a month that are tagged "couldn't find article."

## Before and after

![Two flowcharts of a support agent finding a help article. Today, the agent opens and reads articles one at a time. After the change, the agent uses three filters and reads one-sentence summaries. The numbered steps are listed under Process steps.](housebuddy-process-before-after.png)

The same flows are written out under [Process steps](#process-steps).

## Key decisions

- **A standard, not only a cleanup.** I chose to set a standard for how articles are tagged and summarized, backed by a yearly audit, instead of only cleaning up the existing 600 articles, because a one-time cleanup wouldn't last. Without a standard, writers would keep creating articles the same way.
- **Three filters.** I chose three filters (user type, article type, and product) instead of tagging articles only by article type and product, because different users have different experience and needs, and those change which processes they want to perform.
- **An 85% target.** I set the search success target at 85% instead of 75%, because search results will become more specific to what a user is searching for, and over time the gaps in missing information can be filled with new or updated articles.

## Root cause analysis

**Problem:** Support agents and customers can't find the right help article to use.

1. **Why?** Articles overlap, and they aren't labeled by type, product, or who they are written for.
2. **Why?** Over the past five years, articles were created as they were needed, even if similar articles already existed.
3. **Why?** Writers had no easy way to see which articles existed, who they were for, and why they existed.
4. **Why?** There was no standard that every writer had to follow to check for existing articles, tag articles, and write summaries.

**Root cause:** HouseBuddy has no shared standard for creating and labeling help articles.

## Success metrics

| Metric | Today | Target | By when | Why |
| --- | --- | --- | --- | --- |
| Help center searches that succeed | 41% | 85% | 3 months after launch | Tags and summaries make it easier to find articles specific to users' goals |
| Cases tagged "couldn't find article" | About 300 a month | 50 a month | 4 months after launch | Users become familiar with the filters and how they work |
| Average handle time for "how do I" cases | 11 minutes | 7 minutes | 6 months (two quarters) after launch | Support agents learn the new tagging system and find articles faster |

**Assumption:** After launch, the searches that still fail are mostly for articles that don't exist yet and need to be written.

## Stakeholders

### Stakeholder map

| Stakeholder | Power | Interest | Why | How to work with them |
| --- | --- | --- | --- | --- |
| Dana Ruiz, Director of Customer Support (sponsor) | High | High | Approves the final product and determines if it is successful | Work with them closely |
| Marcus Lee, Tier 1 support lead | Low | High | Their team relies on the help center when answering customer questions and training new staff, but they don't approve the project | Keep them informed and ask for their input |
| Priya Shah, Knowledge Base Manager | High | High | Owns the articles and the review process, and is responsible for managing articles and tagging them correctly | Work with them closely |
| Tom Becker, Salesforce administrator | High | Low | Sets up the system and decides whether changes are possible, but doesn't use the help center themselves | Keep them satisfied, and check early that each change can be built |
| Sam Patel, compliance analyst | High | Low | Works with legal to ensure articles carry the correct disclaimers and could hold up the launch, but only the value estimate articles affect their work | Keep them satisfied, and get their review before launch |
| Alicia Grant, product manager for reports | Low | High | Wants articles to show up when they are needed and not be hidden unnecessarily, but doesn't approve the project | Keep them informed, and ask them to confirm the product tags |
| Article writing teams | Low | High | Responsible for updating content and applying tags, but not part of deciding how the help center is arranged | Keep them informed, and train them on the new standard |
| Customers (agents and lenders) | Low | High | Want to find what they need easily, but don't approve the project. Their search success decides what gets changed later | Keep them informed, and collect their feedback and test results |
| Jen Okafor, Tier 2 support lead | Low | Low | The change isn't something their team asked for, although it would help them find information faster | Check in periodically |

### RACI

R = Responsible (does the work), A = Accountable (has the final say), C = Consulted (gives input before), I = Informed (told after).

| Task | R | A | C | I |
| --- | --- | --- | --- | --- |
| Write the requirements | Business analyst | Dana Ruiz | Priya Shah, Tom Becker, Marcus Lee, Sam Patel | Article writing teams |
| Set up the filters | Tom Becker | Priya Shah | Business analyst, Alicia Grant | Dana Ruiz, article writing teams |
| Tag all 600 articles | Article writing teams | Priya Shah | Alicia Grant | Dana Ruiz |
| Run UAT | Business analyst, UAT testers | Priya Shah | Tom Becker | Dana Ruiz |
| Approve the launch | Dana Ruiz | Dana Ruiz | Priya Shah, Tom Becker, Sam Patel | Article writing teams, Marcus Lee, Jen Okafor |
| Train writers on the new standard | Priya Shah | Priya Shah | Tom Becker, business analyst | Article writing teams, Dana Ruiz |

## Process steps

**Scene:** a lender calls Tier 1 support and asks how to export a Comparable Sales Report.

### Current process (today)

1. Customer calls with a "how do I" question.
2. Support agent searches the help center for a how-to article about the product.
3. The results show every article that contains the words the agent typed.
4. The agent opens and reads articles one at a time to decide which one explains the steps for the right product and user.
5. **Decision: did the agent find the right article?**
    - **Yes:** the agent walks the customer through the steps and closes the case.
    - **No:** the agent escalates the case to a Tier 2 agent.

### Future process (after the change)

1. Customer calls with a "how do I" question.
2. Support agent searches the help center, then selects the user type, article type, and product filters.
3. The results show only articles that are tagged for all three filters.
4. The agent reads the one-sentence summary under each title to pick the right article, without opening them.
5. **Decision: did the agent find the right article?**
    - **Yes:** the agent walks the customer through the steps and closes the case.
    - **No:** the article likely needs to be created. The agent escalates the case to a Tier 2 agent and reports the missing article to the Knowledge Base Manager.

## Requirements

| ID | Requirement |
| --- | --- |
| REQ-01 | Each article must include a one sentence summary that displays alongside each article name in the search results that describes what the article covers and who the article is for (agents, homebuyers, lenders, or any combination of the three). |
| REQ-02 | Each article must tag the product the article references, the users (agents, lenders, or homebuyers) that the article is written for, and the article type (how-to, reference, or concept) so that users can easily filter and search for articles that they need. |
| REQ-03 | When a user applies a filter, the results must show only articles with all the selected filters tagged so that users can find articles about certain products that are written for them. |
| REQ-04 | For each process (for example, exporting a Comparable Sales Report), the knowledge base must have only one article so that only one article needs to be updated when products change. |
| REQ-05 | Each article's changelog must show a dated entry from the past 12 months for a yearly audit performed by the team responsible for writing it to ensure it is up-to-date and contains only relevant information. |

### Notes

- **Changelogs (REQ-05):** An article's changelog is updated whenever the article changes, including when it is first published. The first-published entry counts for a new article's first 12 months.
- **Release notes:** Each article type, such as how-to or reference, has its own combined release notes that show what changed in each sprint, if anything.

### Future improvements

- **Automatic audience filter:** Apply the user type filter automatically based on the user's profile type. Users can still add other filters themselves.
- **Homepage:** Users land on a homepage that lists all published articles sorted by type (reference, how-to, and concept). The same types appear as tags in the article and in the filters menu.
- **Key term search:** Users can combine key terms with filters, and results show only the articles that match, in order of relevance.

## User stories


![Jira timeline for the KBT space showing five epics: Discovery and stakeholders, Process mapping, Requirements, User stories, and UAT. The User stories epic is expanded to show six stories, KBT-11 to KBT-16.](housebuddy-jira-user-stories.png)

### US-01: New lender filters for how-to articles (REQ-03)

As a new lender, I want to filter for how-to articles on the Market Trends Report so that I can learn how to search by ZIP codes I work in to research the pricing trends for homes being sold.

**Given** I'm a new lender on the help center search page, **when** I select to filter to how-to articles written for lenders about the Market Trends Report, **then** I see only articles that match all the filters I selected.

### US-02: Homebuyer filters for concept articles (REQ-03)

As a homebuyer, I want to filter for concept articles on the Home Value Estimate tool so that I can understand what decides the estimated value before I commit to buying a home at its listed price.

**Given** I'm a homebuyer on the help center search page, **when** I select to filter to concept articles written for homebuyers about the home value estimate tool, **then** I see only articles that match all the filters I selected.

### US-03: Support agent reads summaries in search results (REQ-01)

As a Tier 1 support agent, I want to see a one sentence summary under each article name in the search results so that I can walk a customer through the correct steps while the customer is on the phone.

**Given** I'm a Tier 1 support agent on a call, **when** I search for export options for reports, **then** each article in the results shows a one sentence summary that says what the article covers and who the article is for.

### US-04: Knowledge Base Manager checks article tags (REQ-02)

As the Knowledge Base Manager, I want every article to have product, user type, and article type tags so that users can find what they are looking for by using tags.

**Given** a published help article, **when** I open the article, **then** I see at least one product tag, at least one user type tag, and at least one article type tag.

### US-05: Article writer updates one article per process (REQ-04)

As an article writer, I want only one article to exist for each process so that I can update it when a product changes.

**Given** the process of exporting a Comparable Sales Report, **when** I search for articles that explain how to do it, **then** I find only one article to update.

### US-06: Knowledge Base Manager checks yearly audits (REQ-05)

As the Knowledge Base Manager, I want to see when the article was last audited in each article's changelog so that I know if it was checked within the past year.

**Given** a published help article, **when** I open the changelog, **then** I see a dated entry from the past 12 months showing it was included in the audit.

Note: For an article published less than 12 months ago, the first-published entry counts (see the REQ-05 note under [Requirements](#requirements)).

## UAT test plan

### Who tests

| Tester | What they test | Why this person | Story |
| --- | --- | --- | --- |
| New lender | Whether they can find articles by using filters | They aren't familiar with all the articles that exist | US-01 |
| Homebuyer | Whether filters limit articles by article type and product | They want to understand how to use a particular product for their homebuying journey | US-02 |
| Tier 1 support agent | Whether summaries show up as part of the search results | Summaries help them decide more effectively which article to open when helping customers | US-03 |
| Knowledge Base Manager | Whether each article has tags applied and has been audited within the past year | They own the articles and the review process, and they make sure information is accessible and maintained for end users | US-04, US-06 |
| Article writer | Whether only one article exists for each process | They want to limit the total number of articles that need to be updated whenever a product or process is changed | US-05 |

### Scope

**In scope:** REQ-01 to REQ-05.

**Out of scope:**

- Whether the steps in each article match the product, because no requirement covers it. Writers check this before they publish.
- Whether the user type filter is applied automatically based on the user's profile, because this is part of a future improvement.
- Whether articles are sorted by type on a homepage that lists all published articles, because this is part of a future improvement.
- Whether key terms can be combined with filters to further narrow results, because this is part of a future improvement.

### Where and when

**Where:** Testing happens in the test copy (sandbox) because it prevents users from being directly impacted while they are using the platform.

**When:** Testing starts after filters, tags, and summaries are created and duplicate articles are merged, and ends before the updates are made public.

### When a test fails

1. The tester records the steps they took before the failure, what they expected to see, and what they saw instead.
2. The problem is logged in the issue tracker (Jira).
3. The article writer fixes missing or incorrect tags and summaries. The Salesforce administrator fixes broken filters.
4. The tester who found the problem repeats the same steps, and the test counts as passed only if it works.

### Launch criteria and sign-off

**Ready to launch when:** Every test for REQ-01 to REQ-05 has passed.

**Launch can still go ahead if:** All filters work, and no more than 5% of the 600 articles (30) are missing a tag or summary, because those can be updated in the following sprint, before they affect many users' searches. Each one is logged in Jira with a date to fix it.

**Sign-off:** Dana Ruiz, Director of Customer Support, gives the final yes because they are the stakeholder who sponsored the change. Tom Becker, the Salesforce administrator, confirms that the filters work first.

## UAT test cases

### TC-01: New lender filters for how-to articles (US-01, REQ-03)

**Tester:** New lender

**Steps**

1. Open the help center search page.
2. Select **Lender** for the user type filter.
3. Select **How-to** for the article type filter.
4. Select **Market Trends Report** for the product filter.

**Expected result:** At least one article appears, and every article shown is tagged Lender, How-to, and Market Trends Report.

### TC-02: Homebuyer filters for concept articles (US-02, REQ-03)

**Tester:** Homebuyer

**Steps**

1. Open the help center search page.
2. Select **Homebuyer** for the user type filter.
3. Select **Concept** for the article type filter.
4. Select **Home Value Estimate** for the product filter.

**Expected result:** At least one article appears, and every article shown is tagged Homebuyer, Concept, and Home Value Estimate.

### TC-03: Support agent reads summaries in search results (US-03, REQ-01)

**Tester:** Tier 1 support agent

**Steps**

1. Open the help center search page.
2. Search for "export options for reports."
3. Read the text under each article name in the results.

**Expected result:** At least one article appears, and every article shown has a one sentence summary that says what the article is about and who it is for.

### TC-04: Knowledge Base Manager checks article tags (US-04, REQ-02)

**Tester:** Knowledge Base Manager

**Steps**

1. Open the help article "Export a Comparable Sales Report."
2. Read the tags on the article.

**Expected result:** The article has at least one user type tag, at least one product tag, and at least one article type tag.

### TC-05: Article writer finds one article per process (US-05, REQ-04)

**Tester:** Article writer

**Steps**

1. Open the help center search page.
2. Search for "export Comparable Sales Report."
3. Scan each article in the results to see if it includes directions on exporting the report.

**Expected result:** Exactly one article includes directions on exporting a Comparable Sales Report.

### TC-06: Knowledge Base Manager checks yearly audits (US-06, REQ-05)

**Tester:** Knowledge Base Manager

**Steps**

1. Open the help article "Export a Comparable Sales Report."
2. Open the article's changelog.

**Expected result:** The changelog has an entry dated within the past 12 months showing that the article was reviewed as part of the yearly audit or was first published.

## Traceability matrix

This table shows that every requirement has at least one user story and one UAT test case.

| Requirement | Story | Jira | Test case |
| --- | --- | --- | --- |
| REQ-01 Summaries | US-03 | KBT-13 | TC-03 |
| REQ-02 Tags | US-04 | KBT-14 | TC-04 |
| REQ-03 Filters | US-01, US-02 | KBT-11, KBT-12 | TC-01, TC-02 |
| REQ-04 One article per process | US-05 | KBT-15 | TC-05 |
| REQ-05 Yearly audit | US-06 | KBT-16 | TC-06 |
