---

## Iteration 1 Domain Model
<img width="413" alt="image" src="https://github.com/user-attachments/assets/b229064e-a082-4702-bede-7be479b977d2">

Each Choice has only one Question, but each Question can have many Choices.

---

## Iteration 3 Domain Model
<img width="430" alt="image" src="https://github.com/user-attachments/assets/14baf6b9-183d-4e8b-995f-1dc0494bf620">

Vote represents the relationship between Choice and User, each Vote has one User and one Choice, and User can Vote many Choices up to many Questions.

```python
def votes(choice: Choice) -> int:
    """Return the total number of votes for a choice."""
    return self.objects.filter(choice=choice).count()