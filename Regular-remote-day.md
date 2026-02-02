### We meet on the first Monday each month from 11 am Europe/Berlin to 5 pm Europe/Berlin on Slack for remote contribution day. 

[Team Channel on typo3.slack.com](https://app.slack.com/client/T024TUMLZ/CSQ8T0VS5)  
[Kanban board](https://github.com/orgs/TYPO3BestPractices/projects/2/views/1)

## Next remote day: 2026-02-02 11:00

Planned attendees so far:

- Eike
- Oli
- Daniel
- Anna

11:00 (Berlin time) kick-off Huddle agenda:

0. Preparation: Archive done column from last time
1. welcome!
2. times: 11:00 – 17:00 (Berlin time)
3. introduction round, and check-in: How am I feeling?
4. sprint rules and roles
5. explain board, huddle
6. explain sprint goals, and who will work on what today?
7. What do I need that the sprint will be awesome for me?
8. Who would be willing to write a (short) report for [news.typo3.com](https://news.typo3.com/)?
9. Create photo (screenshot of huddle) from all participants. Participants can leave the huddle or turn off camera if they prefer not to be on the photo as real human but with their avatar or not at all).
10. Notify channel that we will skip today's team call, if there would be one.

16:45 finishing huddle (MESZ) agenda:

1. Party, e.g. number of commits and tasks done today.  
   `git fetch; git log --format=format:"%h %an %s" 6259f94..origin/main | grep -v dependabot`  
   https://github.com/TYPO3BestPractices/tea/commits/main?since=2026-02-01&until=2026-02-03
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

Also check out our general team rules at: https://typo3.community/contribute/teams-committees/best-practices

## Sprint goals

### Overall goals
* have a good time
* learn new things
* find out if you'd like to join the Best Practices team
* contribute towards the technical goals

### Technical goals

- [ ] More CI love
  - [ ] Check the TODOs in [Stefan's PR](https://github.com/TYPO3BestPractices/tea/pull/1936) (Oli)
  - [ ] Get the [stylelint update](https://github.com/TYPO3BestPractices/tea/pull/1946) to work (Anna)
  - [ ] [In the `check:static` Composer script, lint the PHP before running the fixer](https://github.com/TYPO3BestPractices/tea/issues/1859) (issue)
  - [ ] [Unify the Composer script names related to PHP-CS-Fixer](https://github.com/TYPO3BestPractices/tea/issues/1861) (issue)
  - [ ] [Add composer caching for GitHub Actions that use  `runTests.sh` now](https://github.com/TYPO3BestPractices/tea/issues/1675) (issue)
  - [ ] [Run all unit and functional tests in the scheduled weekly run](https://github.com/TYPO3BestPractices/tea/issues/1848) (issue)
  - [ ] [Switch the code coverage collection on GitHubActions to use `runTests.sh`](https://github.com/TYPO3BestPractices/tea/issues/1802) (issue)
  - [ ] [Add more DBMS to CI](https://github.com/TYPO3BestPractices/tea/issues/1152) (issue)
  - [ ] [Migrate from coveralls.io to CodeCoverageSummary](https://github.com/TYPO3BestPractices/tea/issues/1817) (issue)
- [ ] move some settings from TypoScript setup to FlexForms
  - [ ] Oli: [Add flexforms for the Tea plugins](https://github.com/TYPO3BestPractices/tea/issues/1570) (issue)
- [ ] improve the documentation
  - [ ] [issues tagged "documentation"](https://github.com/TYPO3BestPractices/tea/labels/documentation)
- [ ] `runTest.sh` work
  - [ ] [Align our `runTests.sh` with the Core instance more](https://github.com/TYPO3BestPractices/tea/issues/1841) (issue)
  - [ ] [Error on execute `composerNormalize` from `runTests.sh` locally ](https://github.com/TYPO3BestPractices/tea/issues/1856)(issue)
  - [ ] [Add `checkStatic` command to `runTests.sh`](https://github.com/TYPO3BestPractices/tea/issues/1866) (issue)
  - [ ] [Add `fix` command to `runTests.sh`](https://github.com/TYPO3BestPractices/tea/issues/1855) (issue)
  - [ ] [Check if we should adapt our RST rendering check to what the Core does](https://github.com/TYPO3BestPractices/tea/issues/1711) (issue)
  - [ ] [Align the directory and file names in `Build/` with the Core conventions](https://github.com/TYPO3BestPractices/tea/issues/1858) (issue)
  - [ ] [Migrate from composer scripts to `runTests.sh`](https://github.com/TYPO3BestPractices/tea/issues/1750) (meta-issue)
  - [ ] [issues tagged `runTests.sh`](https://github.com/TYPO3BestPractices/tea/issues?q=is%3Aissue%20state%3Aopen%20label%3ArunTests.sh)
- [ ] More love for the FE editor tests
  - [ ] Daniel: [Port more functional tests for the FE editor from seminars to Tea](https://github.com/TYPO3BestPractices/tea/issues/1846)(issue) (Daniel)
- [ ] TYPO3 V13 support
  - [ ] [Make the plugin a CType](https://github.com/TYPO3BestPractices/tea/issues/1332) (issues)
  - [ ] [Add support for TYPO3 V13](https://github.com/TYPO3BestPractices/tea/issues/1641) (issue)
- [ ] Add a BE module
  

## Attendees and contributors

### First-time contributors
- None

## Learnings

- …