# :runner: TYPO3 Best Practices monthly remote sprint

## :calendar: Date and time

- Date:
  - first Monday of each month
  - next:
    - 2026-11-02
    - 2026-12-07
    - 2027-01-04
    - 2027-02-01
- Times: 11:00-17:00 (Berlin time)

## :telephone_receiver: Communication channels

- We use the [Team Channel on typo3.slack.com](https://app.slack.com/client/T024TUMLZ/CSQ8T0VS5) for chat and group calls/huddles.
- [Kanban board](https://github.com/orgs/TYPO3BestPractices/projects/2/views/1)

## :clipboard: Preparation of the sprint (for new attendees)

1. Check out our https://github.com/TYPO3BestPractices/tea/blob/main/CONTRIBUTING.md
2. Please install ext:tea https://github.com/TYPO3BestPractices/tea/  
   You can use the introduction package as a TYPO3 base, or use https://github.com/oliverklee/TYPO3-testing-distribution.  
   Feel free to use DDEV for local development: https://ddev.readthedocs.io/en/stable/  
   More on setting up the local development environment: https://docs.typo3.org/p/ttn/tea/4.0/en-us/Environment.html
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

- Anna
- Felix? (needs to check with his family)
- Heiko? (needs to confirm with his employer)
- Karsten
- Marcel? (needs to confirm with his employer)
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
    - [ ] [add support for TYPO3 14LTS](https://github.com/TYPO3BestPractices/tea/issues/2253) (Oli)
    - [ ] [More CI love](https://github.com/TYPO3BestPractices/tea/issues?q=is%3Aissue%20state%3Aopen%20label%3Aci%20milestone%3A%225.0.0%3A%20Drop%20support%20for%20TYPO3%2012LTS%20and%20PHP%208.1%2C%20add%20support%20for%20TYPO3%2014LTS%22)
    - [ ] [`runTest.sh` work](https://github.com/TYPO3BestPractices/tea/issues?q=is%3Aissue%20state%3Aopen%20label%3ArunTests.sh%20milestone%3A%225.0.0%3A%20Drop%20support%20for%20TYPO3%2012LTS%20and%20PHP%208.1%2C%20add%20support%20for%20TYPO3%2014LTS%22)
    - [ ] [add more tests](https://github.com/TYPO3BestPractices/tea/issues?q=is%3Aissue%20state%3Aopen%20label%3Amore-tests%20milestone%3A%225.0.0%3A%20Drop%20support%20for%20TYPO3%2012LTS%20and%20PHP%208.1%2C%20add%20support%20for%20TYPO3%2014LTS%22)
    - [ ] [improve the documentation](https://github.com/TYPO3BestPractices/tea/issues?q=is%3Aissue%20state%3Aopen%20label%3Adocumentation%20milestone%3A%225.0.0%3A%20Drop%20support%20for%20TYPO3%2012LTS%20and%20PHP%208.1%2C%20add%20support%20for%20TYPO3%2014LTS%22)
- :guide_dog: short tour of the workflow on GitHub
  - the board and the different columns
  - the metadata of an issue
  - the metadata of a PR
  - the project metadata = the board
  - The creator of an issue or PR is responsible for setting the metadata.
  - The status of a PR on the board and the Slack review requests should always be up to date and in sync.
  - To (re)request a review:
    1. Request a review from "TYPO3BestPractices/contributors".
    2. Move the PR to the "To review" column.
    3. Post (again) in the team channel:
       > Looking for a review:
       > [TASK] Align the build folder structure with the TYPO3 Core<br>
       > https://github.com/TYPO3BestPractices/tea/pull/2368<br>
  - To start a review:
    1. Put an :eyes: reaction on the Slack post.
    2. Move the PR to the "In Review" column.
    3. After the review, add :heavy_check_mark: to the Slack message and remove the :eyes:.
    4. Then either merge the PR, or let it auto-move back to the "In Progress" column.
- :clipboard: Planning round: Who start with which task(s) today?
  - Anna
  - Felix:
  - Heiko:
  - Karsten:
  - Marcel:
  - Oli:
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
  - date: 2026-12-07
  - Who will be there?
  - Who will prepare the Board and the wiki page?
  - Who will be the facilitator?
- :heart: Checkout round: How am I feeling?

:speech_balloon: Feedback items and learnings from today:
