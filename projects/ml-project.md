# Can we predict who will survive a disaster?

## The business question
Can passenger details help predict who survived the Titanic?

## The data
Passenger records: 891 people with known outcomes and 418 people whose outcomes we needed to predict. Details included ticket class, sex, age, family aboard and fare. Some ages and fares were missing, so I filled them with typical values.

## What I did
I tested two prediction methods against a simple "always guess the most common outcome" baseline. I checked each one on data it had not seen before, tuned the settings, and chose a final model that used six passenger details.

## What I found
The notebook did not save its accuracy scores, so I can't report a result here.

## Why it matters
The same steps can predict customer behavior, such as who might cancel a service, so a company can act early.

## Tools
Python, pandas, scikit-learn

👉 [See my full notebook](https://github.com/bschweit-hub/portfiolo/blob/main/Titanic_Machine_Learning_from_Disaster%20(1).ipynb)
