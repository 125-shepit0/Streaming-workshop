# DLT Homework Analysis

This document contains the analysis performed on the downloaded NYC Yellow Taxi dataset for June 2009.

## Questions and Answers

1. **What is the start date and end date of the dataset?**
   - **Answer:** 2009-06-01 to 2009-07-01

2. **What proportion of trips are paid with credit card?**
   - **Answer:** 26.66% (2,666 of 10,000 trips)

3. **What is the total amount of money generated in tips?**
   - **Answer:** $6,063.41

## Analysis Code

The following Python script was executed in the terminal to compute these statistics from the downloaded JSONL file:

```python
import json
import datetime
from collections import Counter

fname='yellow_tripdata_2009-06.jsonl'
start=None
end=None
credit=0
tips=0.0
total=0
payment_types=Counter()

with open(fname) as f:
    for line in f:
        rec=json.loads(line)
        # compute date range
        dt = rec.get('Trip_Pickup_DateTime')
        if dt:
            d = datetime.datetime.fromisoformat(dt)
            if start is None or d < start:
                start = d
            if end is None or d > end:
                end = d
        # payment type stats
        pt = rec['Payment_Type']
        payment_types[pt] += 1
        if pt.startswith('Credit'):
            credit += 1
        # tip total
        tips += float(rec['Tip_Amt'])
        total += 1

print('start', start)
print('end', end)
print('payment distribution', payment_types)
print('credit count', credit, 'of', total)
print('tips', tips)
```

This code produced the numerical results listed above.
