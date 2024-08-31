## Iteration 2 Plan

### Goal for the Iteration
The goal for this iteration is to enhance the KU Polls application by adding an end date to polls, improving the user navigation and page layout, and externalizing configuration data for better security. Additionally, the iteration aims to automate the testing process to ensure the reliability and quality of the application.

### Milestone(s)
1. A new attribute `end_date` is added to the `Question` model, allowing polls to have an optional ending date for voting.
2. Navigation between pages is enhanced, with direct links added and a consistent user interface for navigating to poll results and returning to the list of polls.
3. A GitHub Action is set up to run unit tests on every commit and pull request automatically.
4. Configuration settings like SECRET_KEY, DEBUG, ALLOWED_HOSTS, and TIME_ZONE are externalized using python-decouple.

### Features to Implement
1. Update the `Question` model to include an `end_date` attribute.
2. Implement methods (`is_published` and `can_vote`) to determine poll status.
3. Write unit tests to validate the new functionality.
4. Redirect the base URL to the polls index page.
5. Add navigation links to facilitate easier movement between the list of polls, detail pages, and results pages.
6. Remove the "Vote Again" link.
7. Improve the appearance of the voting results page using CSS or tables for better alignment and presentation.
8. Use `python-decouple` to manage sensitive and environment-specific configuration settings.
9. Set up a GitHub Action to automatically run tests on each commit or pull request.
10. Add a test status badge to the `README.md`.

### Acceptance Criteria
1. The `end_date` attribute in the `Question` model works correctly, allowing voting only within the specified timeframe.
2. The `is_published` and `can_vote` methods perform as expected and pass all unit tests.
3. The voting results page is visually improved, with choices and votes aligned properly.
4. The application runs correctly using environment variables from `.env`.
5. The badge in `README.md` reflects the status of the tests.
6. All unit tests must pass.