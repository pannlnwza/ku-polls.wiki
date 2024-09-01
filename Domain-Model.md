## Iteration 1 Domain Model
<img width="638" alt="Screenshot 2567-09-01 at 18 17 59" src="https://github.com/user-attachments/assets/1a09f8aa-6f06-4e2b-abcb-168da41894c2">

- `Question` represents a poll question in the application, storing the text of the question, and its publication date.
- `Choice` represents an answer option associated with a specific question, storing the text of the choice and the number of votes it has received. 

Each `Choice` is linked to a `Question`, allowing one question to have multiple choices.