# Activity Counter

**Do students who walk more report higher energy when they sleep for similar amounts of time?**

[Interactive exhibit](https://steps-and-spark-study.lovable.app) · [Analysis notebook](Activity_Counter.ipynb)

In 75 complete course records, daily steps and self-reported energy were positively associated. The association was strongest in the group reporting less than seven hours of sleep. This observational sample cannot establish causation.

| Sleep duration | Records | Pearson r |
| --- | ---: | ---: |
| Under 7 hours | 34 | 0.724 |
| 7 to under 8 hours | 30 | 0.446 |
| 8 hours or more | 11 | 0.457 |
| All complete records | 75 | 0.561 |

![Mean energy for lower and higher activity groups by sleep duration](chart2.png)

## How we checked the result

We removed exact duplicates, checked ranges and missing values, and flagged extreme step counts. We split activity at the median of the complete sample and compared mean energy within each sleep band.

The choice of records matters. Using only steps and energy, including one extreme observation changed the correlation from 0.548 to −0.134. That record lacked valid sleep data, so it was excluded from both complete-case comparisons. Recruitment was undocumented, energy was self-reported and the longest-sleep group had just 11 records.

![Distribution of daily step counts](chart1.png)

## Run locally

Use Python 3.10+ and an authorized copy of the course dataset. Put `5_physical_activity.csv` next to the notebook.

```sh
python -m pip install -r requirements.txt
python -m jupyter lab Activity_Counter.ipynb
```

Run the cells in order. Raw records, cleaned rows and individual scatter points stay local. The repository includes only aggregate figures and a notebook with cleared outputs. Clear outputs before committing a new run.

## Credits

RP09 Data Science team project by Gand Alharbi, Tala Alharbi and Aljawharah Alshaban. Data source: course training dataset 5, Physical Activity.
