<a href="https://ardjmand.github.io/predictive-analytics/"><img src="banner.jpg" alt="The data for Predictive Analytics. One line of Python brings a table into your notebook."></a>

This page has the tables of the course **Predictive Analytics** at Ohio University. You load them with one line of Python.
The website of this page explains every step: **[ardjmand.github.io/predictive-analytics](https://ardjmand.github.io/predictive-analytics/)**

## Load a table

Copy this code into the first code cell of your notebook in Google Colab, and run it.

```python
import pandas as pd

viewers = pd.read_csv("https://ardjmand.github.io/predictive-analytics/viewers.csv")
viewers.head()
```

For another table, change the name of the file at the end of the address.

## The tables

| File | What one row is | Rows | Columns | Used in |
|---|---|---|---|---|
| [viewers.csv](https://ardjmand.github.io/predictive-analytics/#viewers) | The viewers of Pondside. One row is one viewer on May 31, 2026. | 5,000 | 12 | Module 1 |
| [orders.csv](https://ardjmand.github.io/predictive-analytics/#orders) | The orders of Porchlight. One row is one order between September 1 and November 30, 2026. | 4,000 | 10 | Module 2 |

The companies in these tables are invented. We made the numbers for this course.

## What happens when you run the line?

1. **The table is a file on GitHub.** GitHub is a website where people store files and share them. The files here are public, so you do
   not need an account.
2. **Your code has the address of the file.** `ardjmand.github.io` is the website of your instructor, `predictive-analytics` is the folder
   of this course, and `viewers.csv` is the file.
3. **You get a copy.** You can change your copy, and the file here stays the same. When your Colab session ends, your copy is gone.
   Run the cell again, and you have a new one.

## If it does not work

- `HTTP Error 404: Not Found` means that there is no file at this address. Compare every letter, or copy the code from here.
- `name 'pd' is not defined` means that Python does not know pandas yet. Run the cell with `import pandas as pd` first.

---

Made for teaching by Ehsan Ardjmand, Ohio University.
