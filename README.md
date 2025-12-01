## Heredity

This project estimates **how likely each person in a family is to carry a certain gene and show a related trait** (for example, a genetic condition).

You give the program a small family tree and some information about who has the trait.  
The code then uses a basic probability model to work out, for every person:

- **How likely they are to have 0, 1, or 2 copies of the gene**
- **How likely they are to show the trait**

You don’t need to understand the math details to use it — the script handles that internally using the probabilities defined in `PROBS` inside `heredity.py`.

### How the model thinks

- If a person has **no parents listed** in the CSV, the program assumes they get the gene from the general population (with fixed base probabilities).
- If a person **has parents listed**, the program assumes each parent can pass the gene down, with a small chance of mutation.
- People with **more copies of the gene** are more likely (but not guaranteed) to show the trait, based on fixed probabilities in the code.
- The script considers **all possible combinations** of who might have the gene and the trait, keeps only those that match the known data, and then averages everything into final probabilities for each person.

### Data Format

Input CSV files (such as those in the `data` folder) must have columns:

- **`name`**: Person’s name (unique)
- **`mother`**: Name of the mother (blank if unknown/founder)
- **`father`**: Name of the father (blank if unknown/founder)
- **`trait`**: `1` if trait is known to be present, `0` if known to be absent, blank if unknown

### How to Run

From the project directory, run:

```bash
python heredity.py data/family0.csv
```

You can replace `family0.csv` with `family1.csv` or `family2.csv` (or your own similarly formatted file).  
The program will print, for each person, the estimated probabilities for their gene copies and whether they have the trait.
