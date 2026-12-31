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

### Module 1: Foundations

| File | What one row is | Rows | Columns | Used in |
|---|---|---|---|---|
| [viewers.csv](https://ardjmand.github.io/predictive-analytics/#viewers) | The viewers of Pondside. One row is one viewer on May 31, 2026. | 5,000 | 12 | The videos and the preparations, and Homework 2.4 |
| [viewers_raw.csv](https://ardjmand.github.io/predictive-analytics/#raw) | The viewers of Pondside, before the cleaning. It has duplicate rows, missing values and wrong values. | 5,120 | 12 | The video “Clean the table” and Prep 1.3 |
| [gift_orders.csv](https://ardjmand.github.io/predictive-analytics/#shop) | The orders of a gift shop. One row is one order, or one return, between December 1, 2010 and December 9, 2011. | 23,795 | 10 | Homework 1.2 |
| [coffee_tasting.csv](https://ardjmand.github.io/predictive-analytics/#coffee) | The coffee tasting. One row is one person who took part in the tasting. | 4,044 | 7 | Homework 1.3 |
| [stadium_shop.csv](https://ardjmand.github.io/predictive-analytics/#sales) | The shop of the Lakeside Otters. One row is one sale of one evening. | 12 | 5 | In class, Practice 1.2b |
| [apartments.csv](https://ardjmand.github.io/predictive-analytics/#homes) | Apartments near a campus. One row is one apartment. | 80 | 4 | In class, Practice 1.2c |
| [staff_raw.csv](https://ardjmand.github.io/predictive-analytics/#staff) | Two staff lists in one table. One row is one person on one of the lists. | 14 | 5 | In class, Practice 1.3a |
| [loans.csv](https://ardjmand.github.io/predictive-analytics/#loans) | The loans of a small bank. One row is one loan. | 12 | 6 | In class, Practice 1.3b |

### Module 2: Supervised learning

| File | What one row is | Rows | Columns | Used in |
|---|---|---|---|---|
| [orders.csv](https://ardjmand.github.io/predictive-analytics/#orders) | The orders of Porchlight. One row is one order between September 1 and November 30, 2026. | 4,000 | 10 | The videos and the preparations |
| [insurance_costs.csv](https://ardjmand.github.io/predictive-analytics/#customers) | The customers of a health insurer. One row is one customer in one year. | 1,338 | 7 | Homework 2.1 |
| [staff_turnover.csv](https://ardjmand.github.io/predictive-analytics/#employees) | The employees of a firm. One row is one employee. | 1,470 | 12 | Homework 2.2 |
| [bikes_by_hour.csv](https://ardjmand.github.io/predictive-analytics/#bikes) | The bike rentals of every hour. One row is one hour, with its weather. | 17,379 | 12 | Homework 2.3 |
| [car_rentals.csv](https://ardjmand.github.io/predictive-analytics/#car_rentals) | The rentals of Harbor Cars. One row is one rental. | 2,454 | 10 | The review for Exam 1 |
| [car_rentals_clean.csv](https://ardjmand.github.io/predictive-analytics/#car_rentals_clean) | The clean rentals of Harbor Cars. One row is one rental with a price. | 2,400 | 10 | The review for Exam 1 |

### Module 3: Unsupervised learning

| File | What one row is | Rows | Columns | Used in |
|---|---|---|---|---|
| [songs.csv](https://ardjmand.github.io/predictive-analytics/#songs) | The songs of Kettledrum. One row is one song. | 3,000 | 13 | The videos and the preparations |
| [company_ratios.csv](https://ardjmand.github.io/predictive-analytics/#companies) | Financial ratios and bankruptcies. One row is one company in the years 1999 to 2009. | 6,819 | 96 | Homework 3.1 |
| [taxi_pickups.csv](https://ardjmand.github.io/predictive-analytics/#pickups) | Taxi pickups in New York. The table says where each pickup was, in miles from Times Square. | 10,000 | 6 | Homework 3.2 |
| [laptops.csv](https://ardjmand.github.io/predictive-analytics/#laptops) | Fourteen laptops. One row is one laptop. | 14 | 8 | In class, Practice 3.1a |
| [ice_cream.csv](https://ardjmand.github.io/predictive-analytics/#answers) | Two surveys about ice cream. One row is one person. | 12 | 13 | In class, Practice 3.1b |
| [pet_shop.csv](https://ardjmand.github.io/predictive-analytics/#products) | The warehouse of a pet shop. One row is one product. | 14 | 3 | In class, Practice 3.2a |
| [water_leaks.csv](https://ardjmand.github.io/predictive-analytics/#leaks) | Water leaks in an old town. One row is one leak. | 78 | 3 | In class, Practice 3.2b |

### Module 4: Reinforcement and generative AI

| File | What one row is | Rows | Columns | Used in |
|---|---|---|---|---|
| [park.csv](https://ardjmand.github.io/predictive-analytics/#park) | The map of Cartwheel Park. One row is one tile of its map. | 32 | 9 | The videos and Prep 4.1 |
| [messages.csv](https://ardjmand.github.io/predictive-analytics/#messages) | The messages of Cartwheel Park. One row is one message with the team that has to reply. | 120 | 3 | The videos and Prep 4.2 |
| [clothing_reviews.csv](https://ardjmand.github.io/predictive-analytics/#clothing_reviews) | Reviews of an online clothing shop. One row is one review, and it says if the customer recommends the product. | 136 | 4 | Homework 4.2 |
| [warehouse.csv](https://ardjmand.github.io/predictive-analytics/#warehouse) | The warehouse of the robot courier. One row is one tile of the warehouse. | 13 | 8 | In class, Practice 4.1 |
| [repairs.csv](https://ardjmand.github.io/predictive-analytics/#repairs) | Messages to an apartment company. One row is one message, and it says if the repair is urgent. | 86 | 3 | In class, Practices 4.2a and 4.2b |
| [garden_customers.csv](https://ardjmand.github.io/predictive-analytics/#garden_customers) | The customers of a garden center. One row is one customer. | 400 | 7 | The review for Exam 2 |

### Module 5: Final project

| File | What one row is | Rows | Columns | Used in |
|---|---|---|---|---|
| [pools.csv](https://ardjmand.github.io/predictive-analytics/#pools) | The pools of Backstroke Pool Care. One row is one pool. | 400 | 6 | The final project |
| [pool_visits.csv](https://ardjmand.github.io/predictive-analytics/#pool_visits) | The visits of last summer. One row is one visit in the 18 weeks of last summer. | 7,260 | 8 | The final project |

## Where the data comes from

- **viewers.csv:** Pondside is an invented company. We made the numbers for this course.
- **viewers_raw.csv:** Pondside is an invented company. We made the numbers for this course, and we added the mistakes on purpose.
- **gift_orders.csv:** The orders are real. They come from the <a href="https://doi.org/10.24432/C5BW33">Online Retail dataset</a> by Daqing Chen, with the license <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>. We put all products of an order into one row.
- **coffee_tasting.csv:** The answers are real. They come from the Great American Coffee Taste Test by James Hoffmann and the company Cometeer. TidyTuesday publishes the <a href="https://github.com/rfordatascience/tidytuesday/tree/main/data/2024/2024-05-14">full table</a> with the license <a href="https://creativecommons.org/publicdomain/zero/1.0/">CC0</a>. We use 7 of its 57 columns, and we put its twelve kinds of drinks into four kinds. We also added some mistakes on purpose, so that you can repair them.
- **stadium_shop.csv:** The team and its shop are invented. We made the numbers for this course.
- **apartments.csv:** The apartments are invented. We made the numbers for this course.
- **staff_raw.csv:** The companies and the people are invented. We added the mistakes on purpose.
- **loans.csv:** The bank and its customers are invented. We made the numbers for this course.
- **orders.csv:** Porchlight is an invented company. We made the numbers for this course.
- **insurance_costs.csv:** These are not real people. The numbers were made with a computer for the textbook "Machine Learning with R" by Brett Lantz. We took the table from <a href="https://github.com/stedy/Machine-Learning-with-R-datasets">this collection</a>, which says that the data is in the public domain. There, the column costs has the name charges.
- **staff_turnover.csv:** These are not real people. Data scientists at IBM invented the numbers for practice. We took the table from the dataset <a href="https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset">IBM HR Analytics Employee Attrition &amp; Performance</a>. We kept 12 of its 35 columns, and we gave them simpler names. The license of the table is the <a href="https://opendatacommons.org/licenses/odbl/1-0/">Open Database License (ODbL) 1.0</a>, and our table has the same license.
- **bikes_by_hour.csv:** The rentals are real. They come from the <a href="https://doi.org/10.24432/C5W894">Bike Sharing dataset</a> by Hadi Fanaee-T, with the license <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>. We kept only the columns that we need, gave them simpler names, and wrote the weather in American units.
- **car_rentals.csv:** Harbor Cars is an invented company. We made the numbers for this course.
- **car_rentals_clean.csv:** Harbor Cars is an invented company. We made the numbers for this course.
- **songs.csv:** Kettledrum and its songs are invented. We made the numbers for this course.
- **company_ratios.csv:** The data is real. The numbers come from the Taiwan Economic Journal, and the UCI Machine Learning Repository publishes them as <a href="https://doi.org/10.24432/C5004D">Taiwanese Bankruptcy Prediction</a> with the license <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>. We changed two things: the columns have shorter names, and the numbers are rounded to six decimals. The descriptions of the columns are our own words for the names in the source.
- **taxi_pickups.csv:** The pickups are real. The <a href="https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page">Taxi and Limousine Commission</a> of New York City publishes the data of all taxi trips. We took a sample from the examples of <a href="https://github.com/keplergl/kepler.gl-data">kepler.gl</a>, with the license <a href="https://www.apache.org/licenses/LICENSE-2.0">Apache 2.0</a>. We changed four things: we chose 10,000 pickups, we left out some columns, the columns have new names, and we calculated the miles from the position of each pickup.
- **laptops.csv:** The laptops are invented. We made the numbers for this course.
- **ice_cream.csv:** The company and all answers are invented. We made the numbers for this course.
- **pet_shop.csv:** The shop and its products are invented. We made the numbers for this course.
- **water_leaks.csv:** The city and its leaks are invented. We made the numbers for this course.
- **park.csv:** Cartwheel Park and its robot are invented. We made this table for this course.
- **messages.csv:** The park and its messages are invented. We wrote them for this course.
- **clothing_reviews.csv:** The reviews are real. They are 136 of the 23,486 reviews in “Women's E-Commerce Clothing Reviews” by Nick Brooks (<a href="https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews">Kaggle</a>, license CC0). The table has no names, and “retailer” stands for the name of the shop.
- **warehouse.csv:** The warehouse and the points are invented. We made this table for this course.
- **repairs.csv:** The company, its tenants and the messages are invented. We wrote them for this course.
- **garden_customers.csv:** The garden center and its customers are invented. We made the numbers for this course.
- **pools.csv:** The company and its pools are invented. We made the numbers for this course.
- **pool_visits.csv:** The company and its visits are invented. We made the numbers for this course.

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
