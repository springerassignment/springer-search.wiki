
#Task 1:

##General Strategy:

Search functionality, reliability, consistency, performance, stability, etc. Where possible and feasible, tests would be automated across the search stack and not just the front-end.

It is important that all search testing with regard to system integration is carried out in a tightly controlled environment with known static data so that results may be validated during the regression testing cycle.


Both default and advanced search features should behave as per the specifications outlined in ‘Search Tip’ help.

Most of the search logic validation should be covered at the back-end search engine level. However, some aspects of views such as usability and presentation should be covered at the front-end presentation layer (UI).

## Considerations:

Search feature behaviour should comprise two main aspects of testing:
* **Validation:** search/filtering accuracy and integrity (backend search engine, service level tests)
* **Verification:** search interface, usability and results’ presentation (UI)

**Start a new search:**
Verify clicking ‘New Search’ should take user to Search Home page showing all content available. Also, should be reset to default search settings.

**Refining search:**
Verify results are narrowed down as per selection of one or more facets such as Content type, Discipline, Sub-discipline and Language.

Lastly, **exploratory testing** should also be carried out with sundry search permutations and unhappy path scenarios.

## Testing:
New users should be able to read the search guidelines by visiting the link ‘Search Help’

**Advanced search:**
Coverage as per the Search Help. I am taking the liberty to assume a detailed writeup on the coverage of advanced search feature is beyond the scope of this assignment.

**Facet search:**
1) Select multiple facets and verify results are narrowed down accordingly, with all the current facets applied clearly shown in the search header bar. Also check count.
2) Once facet is applied, it should be highlighted in orange on the left panels and it should also be shown in the search header bar.
3) Verify facet can be removed and also verify results count.

## Other considerations:
Verifying **consumption, presentation, usability and navigability** of Search Results:

Verify by default, results include ‘Preview-only’ content. Also deselect ‘Preview-only’ content checkbox following a search and ensure count is 0 as user hasn’t subscribed. Also check advisory about what content was matched if the user were subscribed.

Verify content is only pre-viewable in anonymous mode but available to view/read when subscribed. Click results links and verify page content.

**Sort ordering of results:**
a) Verify default sorting is on relevance.
b) Reorder by selecting ’Newest first’ and verify results.
c) Reorder by selecting ’Oldest first’ and verify results.

**Date Published:**
a) Verify ‘in’ operator behaviour
b) Verify ‘between’ operator behaviour


**Pagination:**
Verify pagination behaviour.

**RSS feed subscription verification**

**Downloading search results as CSV.** 
Verify data preservation and integrity under all columns. Unhappy path: verify performance of CSV download for “all results possible” scenario. Could lead to memory leaks, slowness, eventual unresponsiveness, buffer overflow type errors due to capacity limitations of JVM heap, CSV storage and so on.

**Normal (default) text search:**

1) result matches all words
2) regular words/conjunctions are not considered for search
3) not case-sensitive
4) typos should not be spell checked
5) results should return matches irrespective of authorisation of user.


1) Search by year (number) - say 2010
2) Search using text-prediction. Example: start typing ‘microbiology’.
3) Check case insensitivity of matches by verifying both ‘microbiology’ and ‘microbIOLOGy’ bring back the same number of results.


#Task 2:

The automation strategy should focus on the core components and overall orchestration, regardless of how many times code is released through the day. However, in the best interests of agility of delivery, a core set of key regressions tests should be chosen to form a regression pack, such that the key functionality of the whole system is assessed quickly enough without compromising the quality of the testing cycle. These tests are typically “breadth” tests that cover all important parts of the system behaviour by exercising user journeys in a manner mirroring actual end-use. 

However, there should a comprehensive “full” regression pack, perhaps a nightly one, that covers the system not just “breadth-wise” but also “depth-wise”. Because such comprehensive packs are much longer to run, they should be run once a day to avoid causing bottlenecks to frequent delivery of code.

**1) Individual core component areas for automation.**
Each component service API should be tested in isolation by validating that its interface or “contract” with the outside world (i.e. with other components interacting with this component) is honoured. For example, we would test Core service’s API for various operations such as receiving a request and dealing with it.Typically, when testing one component’s API in isolation, it is prudent to stub out the other components for quicker and efficient tests. 

**2) Orchestration or journey based tests (a.k.a system integration testing)**
The overall journey based testing will ensure that the system is functionally stable, usable and performant to specifications. This would be “black-box” perspective of the system which will ensure that an end-user will be able to use it in the desired way.


#Task 3:

Questions to customer for Forgot password:

a) what information bundle (DOB, post code, Mother’s maiden name, etc) is required to authenticate user is who they say they are
b) type of password reminder security question answer and their case sensitivity
c) new password specifications
d) whether new password is sent to associated email account or mobile or by post.
e) would new password expire by a certain time if unused
f) would there be protection against robots/automated bots through use of captchas, etc?
g) SSL encryption of security question answer

Tools/environment setup:
I would need some test email accounts set up, mobile phone number configured for messaging, etc. This would be on the basis of integration points derived from customer requirements.

Tests:
Apart from happy path user journeys covering the end-to-end flow of how a user should go about retrieving a new password, I would also carry out exploratory testing around negative scenarios, such as, what happens when new password is requested but not used within a stipulated time period, what happens if user requests new passwords in quick succession, and so on. Also worth carrying out some of these tests from multiple user sessions at the same time.



