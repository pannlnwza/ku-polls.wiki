## Iteration 1 Domain Model
<img width="638" alt="Screenshot 2567-09-01 at 18 17 59" src="https://github.com/user-attachments/assets/1a09f8aa-6f06-4e2b-abcb-168da41894c2">

- `Question` represents a poll question in the application, storing the text of the question, and its publication date.
- `Choice` represents an answer option associated with a specific question, storing the text of the choice and the number of votes it has received. 

Each `Choice` is linked to a `Question`, allowing one question to have multiple choices.

## Iteration 3 Domain Model
<img width="1003" alt="Screenshot 2567-09-03 at 14 11 25" src="https://github.com/user-attachments/assets/c928f7b8-2d47-47b3-a5f8-b567f7962a73">

### Using the new Domain Model to Count Votes

To count the total number of votes for a specific choice, we use the Vote model to filter votes based on the given choice and count them efficiently using a single query.

```python
def votes(choice: Choice) -> int:
    """Return the total number of votes for a choice."""
    return Vote.objects.filter(choice=choice).count()
```