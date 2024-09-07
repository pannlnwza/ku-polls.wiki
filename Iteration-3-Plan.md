# Iteration 3 Plan

## Goal for the Iteration
The goal for this iteration is to enhance the application by implementing user authentication, improving user interaction with the voting system, and logging events.

## Milestones
1. Implement user authentication, including login, and logout to manage access to the voting system.
2. Enhance the voting system by allowing users to change their vote, and log user actions such as voting attempts, logins, logouts, and failed logins.
3. Improve the user interface by refining page layouts and providing clear feedback for user actions.
4. Add unit tests and integration tests to verify the new functionalities and ensure the application’s stability.

## Features to Implement
1. Add login and logout functionalities.
2. Restrict access to the voting page to authenticated users only.
3. Allow users to change their vote.
4. Provide clear error messages when users attempt actions that are not allowed.
5. Log successful logins, logouts, and failed login attempts, including the user’s IP address.
6. Provide visual feedback using messages for successful or failed actions.

## Acceptance Criteria
1. Users can register, log in, and log out successfully.
2. Only authenticated users can access the voting page.
3. Users can change their vote.
4. Logs are created for all critical events: login, logout, failed login, and voting actions.
5. All new features and functionalities pass the corresponding unit and integration tests.