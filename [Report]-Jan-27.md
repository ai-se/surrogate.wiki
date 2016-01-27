# Experiment:
- Generate 1000 points -> WHAT + (median, eastwest, random)sampling policy + (SMOTE) + (CART + LR)
- Parameters: Default
- Number of samples: 40

## Raw Data:
[Surrogate_Study.xlsx](https://github.com/ai-se/surrogate/files/106912/Surrogate_Study.xlsx)

### SMOTE with regression doesn't seem to be helping
 - Find neighbors on the decision space
 - randomly select 2
 - objective is weighted average of two neighbors. The weight is dependent on the euclidean distance between the neighbors.

------

# Results:
## Feature Models:
### Models Tried: 
- cellphone
- EIS
- eshop
- Web-Portal

### Recommended Sampling Technique:  
WHAT + EastWest

### Recommended Surrogate: 
- Straight Forward: LR (default parameters: )
- Smartass = Straight Forward

### Exception: 
- EIS: Median point + LR : Does better (check spreadsheet)


------

## POM X:

### Models Used: 
POM A, B, C, D

### Recommended Sampling Technique:  
WHAT + EastWest

### Recommended Surrogate: 
- Straight Forward: LR (default parameters: )
- Smartass = Straight Forward


------

## XOMOX:
- xomo_all
- xomo_flight
- xomo_ground
- xomo_osp
- xomoo2.csv

## REALLY BAD RESULTS

