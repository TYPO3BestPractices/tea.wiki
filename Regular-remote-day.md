# :runner: TYPO3 Best Practices monthly remote sprint

## :calendar: Date and time

- Date:
  - first Monday of each month
  - next:
    - **2026-08-03**
    - 2026-09-07
    - 2026-10-05
    - 2026-11-02
- Times: 11:00-17:00 (Berlin time)

## :telephone_receiver: Communication channels

- We use the [Team Channel on typo3.slack.com](https://app.slack.com/client/T024TUMLZ/CSQ8T0VS5) for chat and group calls/huddles.
- [Kanban board](https://github.com/orgs/TYPO3BestPractices/projects/2/views/1)

## :clipboard: Preparation of the sprint (for new attendees)

1. Check out our https://github.com/TYPO3BestPractices/tea/blob/main/CONTRIBUTING.md
2. Please install ext:tea https://github.com/TYPO3BestPractices/tea/  
   You can use the introduction package as a TYPO3 base, or use https://github.com/oliverklee/TYPO3-testing-distribution.  
   Feel free to use DDEV for local development: https://ddev.readthedocs.io/en/stable/  
   More on setting up the local dev environment: https://docs.typo3.org/p/ttn/tea/4.0/en-us/Environment.html
3. Ensure the extension is working.
4. Chat up one of the [team members](https://typo3.community/contribute/teams-committees/best-practices) on TYPO3 Slack and share your GitHub username so we can invite you.

## :clipboard: Preparation for the sprint (for the organizers)

- archive the "done" column in the board
- update the list of planned attendees according to the planning from our team calls
- update the technical goals according to the planning from our team calls
- remove finished tasks from the technical goals in this document
- add new tasks to the technical goals in this document
- clean up and prioritize the Kanban board

## :construction_worker: Attendees (planned)

For the July 2026 sprint:

- Anna
- Heiko (starting at 12:00)
- Karten
- Oli

## :video_camera: Kick-off call at 11:00 (Berlin time)

We do the kick-off call as a Slack huddle in the [Team Channel on typo3.slack.com](https://app.slack.com/client/T024TUMLZ/CSQ8T0VS5).

- :wave: Welcome!
- :heart: check-in round: How am I feeling?
- :name_badge: introduction round (if someone new is attending)
- :bookmark_tabs: sprint rules
  - There are no stupid questions.
  - We go out of our way to treat each other well.
  - We all do our best to help each other.
  - Ping others via chat if you have questions. That way we can focus on our work and listen to music or whatever helps each of us.
  - Also check out our general team rules at: https://typo3.community/contribute/teams-committees/best-practices
- :tophat: Roles
  - everybody:
    - :construction_worker: contributor: create PRs
    - :eyes: reviewer: review PRs
  - team members
    - :octocat: reviewer/merger: review and merge PRs
    - :angel: supporter: help and support people
    - :musical_score: process builder: facilitate the process and organize the sprint
- :clipboard: organizational stuff
  - :clock1: times: 11:00-17:00, closing call at **16:40**
    - Do we need to change today's times?
  - :keyboard: Post on the team channel if you have a question or need help.
  - :eyes: working with reviews
    - Post on the team channel if you need a review, and include the title and URL of the PR.
    - Everybody is allowed to do reviews.
    - Put the :eyes: reaction on a "need a review" post when you start a review.
    - Put the :white_check_mark: reaction on a "need a review" when you have finished a review, and remove the :eyes: reaction.
    - A single positive review from a team member is a enough for a merge.
  - :telephone_receiver: calls/huddles
    - We use huddles in the **team channel** for the kick-off and closing calls.
    - We use individual huddles for pair programming, for helping someone etc.
  - :grey_question: anything else?
- :checkered_flag: Sprint goals
  - :telescope: overall goals
    - have a good time
    - learn new things
    - find out if you'd like to join the Best Practices team
    - contribute towards the technical goals
  - :wrench: technical goals
    - [x] Release version 4.1.0 (Oli)
    - [ ] extend BE module + functional tests
      - [ ] [Use the page tree in the BE module](https://github.com/TYPO3BestPractices/tea/issues/2075) (Hermann, Felix)
      - [ ] [Add a fulltext search to backend module](https://github.com/TYPO3BestPractices/tea/issues/2039)
      - [ ] [Add a delete button to each tea within the backend module](https://github.com/TYPO3BestPractices/tea/issues/2038)
    - [ ] More CI love
      - [ ] [Run all unit and functional tests in the scheduled weekly run](https://github.com/TYPO3BestPractices/tea/issues/1848) (Oli)
      - [x] [Split the PHPStan jobs](https://github.com/TYPO3BestPractices/tea/issues/1827) (Eike)
      - [ ] [Harden our GitHub workflows](https://github.com/TYPO3BestPractices/tea/issues/2132)
    - [ ] `runTest.sh` work
      - [x] [Update to render-guides 0.39.1](https://github.com/TYPO3BestPractices/tea/issues/2177) (Oli)
      - [ ] [Move the checking and fixing functions into reusable Bash functions](https://github.com/TYPO3BestPractices/tea/issues/2009) (Anna)
      - [ ] [Rework the `composerNormalize` command in `runTests.sh`](https://github.com/TYPO3BestPractices/tea/issues/2169)
      - [ ] [Unify and streamline the `runTest.sh` commands](https://github.com/TYPO3BestPractices/tea/issues/2052)
      - [ ] [Unit and functional tests cannot determine the entry script after `composer check:composer:psr-verify`](https://github.com/TYPO3BestPractices/tea/issues/1948)
      - [ ] [Switch the code coverage collection on GitHubActions to use `runTests.sh`](https://github.com/TYPO3BestPractices/tea/issues/1802) (Stefan)
      - [ ] [Migrate from composer scripts to `runTests.sh`](https://github.com/TYPO3BestPractices/tea/issues/1750) (meta-issue) (Karsten)
      - [ ] [issues tagged `runTests.sh`](https://github.com/TYPO3BestPractices/tea/issues?q=is%3Aissue%20state%3Aopen%20label%3ArunTests.sh)
    - [ ] improve the documentation
      - [ ] [issues tagged "documentation"](https://github.com/TYPO3BestPractices/tea/labels/documentation)
    - [ ] add more tests
      - [x] [Add length validation for the model fields](https://github.com/TYPO3BestPractices/tea/issues/458) (Hermann)
      - [ ] [Add a Fluid view helper and write a functional test for it](https://github.com/TYPO3BestPractices/tea/issues/2168)
    - [ ] 5.0: drop support for TYPO3 12LTS + PHP 8.1, add support for TYPO3 14LTS
- :clipboard: Planning round: Who start with which task(s) today?
- :heart_eyes: Short round: What do I need that the sprint will be awesome for me?
- :newspaper: Planning: Who would be willing to write a (short) report for [news.typo3.com](https://news.typo3.com/)?
- :camera_flash: Create photo (screenshot of huddle) from all participants. Participants can leave the huddle or turn off camera if they prefer not to be on the photo as real human but with their avatar or not at all).

## :video_camera: Closing call call at 16:40 (Berlin time)

- :partying_face: Celebrate the "done" column [on the Kanban board](https://github.com/orgs/TYPO3BestPractices/projects/2/views/1)
- :speech_balloon: Sprint review round:
  - What do I have to celebrate?
  - Which overall goals did I reach today?
  - Which suggestions and wishes do I have for the next sprints?
- :calendar: Planning: next sprint
  - date: 2026-08-03
  - Who will be there?
    - Anna
    - Oli
  - Who will prepare the Board and the wiki page?
    - Eike
  - Who will be the facilitator?
    - Oli
- :heart: Checkout round: How am I feeling?

:speech_balloon: Feedback items and learnings from today:

- Assign those tasks for the next sprint in the closing call:
  - facilitation
  - prepare the board and wiki page
- write the news article soon so you still remember things :-)