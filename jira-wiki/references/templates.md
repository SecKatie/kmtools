# Jira Wiki Markup Templates

## Bug Report
```
h3. Summary
Brief description of the bug

h3. Steps to Reproduce
# Step one
# Step two
# Step three

h3. Expected Result
What should happen

h3. Actual Result
What actually happens

h3. Environment
||Browser||Version||OS||
|Chrome|120.0|Windows 11|
|Firefox|121.0|macOS 14|

{panel:title=Stack Trace|bgColor=#FFFFCE}
{code}
Error: Something went wrong
    at foo.js:42
    at bar.js:17
{code}
{panel}
```

## Feature Request
```
h3. Feature Description
_What feature are you requesting?_

Description of the feature...

h3. Use Case
*Why* is this feature needed?

bq. As a [user type], I want to [action] so that [benefit].

h3. Proposed Solution
{quote}
Detailed solution description
{quote}

h3. Alternatives Considered
* Alternative 1
** Pros: ...
** Cons: ...
* Alternative 2
** Pros: ...
** Cons: ...

h3. Additional Context
Any mockups, examples, or references.
```

## Meeting Notes
```
h2. Meeting: [Topic]
*Date:* YYYY-MM-DD
*Attendees:* [~user1], [~user2], [~user3]

----

h3. Agenda
# Topic one
# Topic two
# Topic three

h3. Discussion Notes
Key points discussed...

h3. Decisions Made
{panel:title=Key Decision}
Summary of what was decided and rationale.
{panel}

h3. Action Items
||Owner||Task||Due Date||Status||
|[~user1]|Complete X|YYYY-MM-DD|Pending|
|[~user2]|Review Y|YYYY-MM-DD|Pending|

h3. Next Meeting
*Date:* YYYY-MM-DD
*Topics:* Follow-up items
```

## Sprint Planning
```
h2. Sprint [Number] Planning
*Sprint dates:* YYYY-MM-DD to YYYY-MM-DD
*Goal:* [Sprint goal statement]

h3. Committed Items
||Issue||Summary||Points||Owner||
|PROJ-123|Feature A|5|[~dev1]|
|PROJ-124|Bug fix B|3|[~dev2]|
|PROJ-125|Task C|2|[~dev1]|

*Total points:* XX

h3. Risks and Dependencies
* Risk: [description]
** Mitigation: [approach]
* Dependency: Waiting on [team/system]

h3. Carryover from Previous Sprint
* PROJ-100 - [reason for carryover]
```

## Release Notes
```
h2. Release [Version]
*Release date:* YYYY-MM-DD

h3. New Features
* *Feature A* - Brief description
* *Feature B* - Brief description

h3. Improvements
* Improved X performance by Y%
* Enhanced Z functionality

h3. Bug Fixes
* Fixed issue where [description] (PROJ-123)
* Resolved [description] (PROJ-124)

h3. Known Issues
* [Description] - workaround: [steps]

h3. Breaking Changes
{panel:title=Breaking Change|bgColor=#FFE4E1}
*What changed:* Description
*Migration:* Steps to update
{panel}
```

## Technical Design Document
```
h1. [Feature Name] Technical Design
*Author:* [~username]
*Status:* Draft | In Review | Approved
*Last updated:* YYYY-MM-DD

----

h2. Overview
Brief description of what this design covers.

h2. Goals and Non-Goals
*Goals:*
* Goal 1
* Goal 2

*Non-goals:*
* Non-goal 1

h2. Background
Context and motivation for this work.

h2. Proposed Solution
h3. Architecture
Description of the architecture...

{code:title=Example}
// Code or pseudocode
{code}

h3. Data Model
||Field||Type||Description||
|id|UUID|Primary key|
|name|String|Display name|

h2. Alternatives Considered
h3. Alternative A
Description and why rejected.

h2. Security Considerations
* Consideration 1
* Consideration 2

h2. Open Questions
# Question 1
# Question 2
```

## Incident Report / Postmortem
```
h1. Incident Report: [Brief Title]
*Severity:* P1 | P2 | P3
*Duration:* YYYY-MM-DD HH:MM to YYYY-MM-DD HH:MM
*Impact:* [Description of user/business impact]

h2. Summary
One paragraph summary of what happened.

h2. Timeline
||Time (UTC)||Event||
|HH:MM|Issue first detected|
|HH:MM|Team alerted|
|HH:MM|Root cause identified|
|HH:MM|Fix deployed|
|HH:MM|Incident resolved|

h2. Root Cause
{panel}
Technical explanation of what caused the incident.
{panel}

h2. Resolution
Steps taken to resolve the incident.

h2. Action Items
||Action||Owner||Due Date||Status||
|Implement monitoring for X|[~user1]|YYYY-MM-DD|Open|
|Add circuit breaker|[~user2]|YYYY-MM-DD|Open|

h2. Lessons Learned
* What went well
* What could be improved
```
