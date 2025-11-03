### We will meet on the first Monday each month starting in 2025 February 3rd from 11 am Europe/Berlin to 5 pm Europe/Berlin on Slack for remote contribution day. 

[Team Channel on typo3.slack.com](https://app.slack.com/client/T024TUMLZ/CSQ8T0VS5)  
[Kanban board](https://github.com/orgs/TYPO3BestPractices/projects/2/views/1)

## Next remote day: 2025-11-03 11:00

Planned attendees so far:

- Oli
- Bernd
- Daniel
- Karsten
- Eike
- …

11:00 (Berlin time) kick-off Huddle agenda:

0. Preparation: Archive done column from last time
1. welcome!
2. times: 11:00 – 17:00 (Berlin time)
3. introduction round, and check-in: How am I feeling?
5. sprint rules and roles
6. explain board, huddle
4. explain sprint goals, and who will work on what today?
7. What do I need that the sprint will be awesome for me?
8. Who would be willing to write a (short) report for news.typo3.org?
9. Create photo (screenshot of huddle) from all participants. Participants can leave the huddle or turn off camera if they prefer not to be on the photo as real human but with their avatar or not at all).
10. Notify channel that we will skip today's team call, if there would be one.
11. (only in November): Decide whether to [drop in-between PHP version jobs for unit and functional tests](https://github.com/TYPO3BestPractices/tea/pull/1834)

November: Decide on [thinning out the test matrix](https://github.com/TYPO3BestPractices/tea/pull/1834)

16:45 finishing huddle (MESZ) agenda:

1. Party, e.g. number of commits and tasks done today.  
   `git fetch; git log --format=format:"%h %an %s" c53f6bd..origin/main | grep -v dependabot`  
   https://github.com/TYPO3BestPractices/tea/commits/main?since=2025-08-31&until=2025-09-01
2. Everyone: What do you have to celebrate, which overall goals did you reach, suggestions for next time?
3. Mention upcoming sprint date and focus (if decided yet).
4. Who will attend our next sprint?
5. Mention next team call on Slack (https://notes.typo3.org/JKT4Cr6tSZehjq0Nu8o65g#).
6. Archive the Done column.
7. Checkout: How am I feeling?

Feedback:
- consistently use Berlin time and 24-hour time format (as UTC tends to confuse people)

## Prepare for sprint

1. Check out our https://github.com/TYPO3BestPractices/tea/blob/main/CONTRIBUTING.md
2. Please install ext:tea https://github.com/TYPO3BestPractices/tea/  
   You can use the introduction package as a TYPO3 base, or use https://github.com/oliverklee/TYPO3-testing-distribution.  
   Feel free to use ddev for local development: https://ddev.readthedocs.io/en/stable/
3. Ensure the extension is working.
4. Please share your GitHub username, so we can invite you.

## Rules

* There are no stupid questions.
* We go out of our way to treat each other well.
* We all do our best to help each other.
* Ping others via chat if you have questions. That way we can focus on our work and listen to music or whatever helps each of us.

Also check out our general team rules at: https://typo3.org/community/teams/best-practices#c13052

## Sprint goals

### Overall goals
* have a good time
* learn new things
* find out if you'd like to join the Best Practices team
* contribute towards the technical goals

### Technical goals

- [x] convert the controller tests to functional tests: Daniel
  - https://github.com/TYPO3BestPractices/tea/issues/1569
  - https://github.com/TYPO3BestPractices/tea/pull/1650
- [x] Migrate configuration files from project root to `Build/` folder
  - https://github.com/TYPO3BestPractices/tea/issues/1782
  - https://github.com/TYPO3BestPractices/tea/issues/1784
  - https://github.com/TYPO3BestPractices/tea/issues/1787
  - https://github.com/TYPO3BestPractices/tea/issues/1788
- [ ] add support for V13: Bernd
  - https://github.com/TYPO3BestPractices/tea/issues/1641
  - https://github.com/TYPO3BestPractices/tea/pull/1652
- [ ] move some settings from TypoScript setup to FlexForms: Oli
  - https://github.com/TYPO3BestPractices/tea/issues/1570
- [ ] improve the documentation: Karsten
  - https://github.com/TYPO3BestPractices/tea/labels/documentation
- [ ] `runTest.sh` cleanup: Eike
  - https://github.com/TYPO3BestPractices/tea/pull/1689
  - https://github.com/TYPO3BestPractices/tea/issues?q=is%3Aissue%20state%3Aopen%20label%3ArunTests.sh

## Attendees and contributors

### Attendees
- @oliverklee
- @DanielSiepmann

### First-time contributors
- None

## Learnings

- …