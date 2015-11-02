## Database Schema

**data**(~~subjectID~~, ~~featureID~~, ~~batchID~~, featureValue) 

_Stores all the data_

**feature**(~~featureID~~, description)

_Feature description (for our reference only)_

**batch**(~~batchID~~, added, description)

_Batch when features were added, so we can have multiple versions of feature extraction in the same database_

**data**(~~batchID~~) ==> **batch**(~~batchID~~)

**data**(~~featureID~~) ==> **feature**(~~featureID~~)

(~~primary key~~) means primary key

---

## ER Digram

![](http://i.imgur.com/rVYxH4H.png)