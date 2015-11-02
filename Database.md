## Database Schema

**data**(~~subjectID~~, ~~featureID~~, ~~batchID~~, featureValue) 

**feature**(~~featureID~~, description)

**batch**(~~batchID~~, added, description)

(~~primary key~~) means primary key

**data**(~~batchID~~) ==> **batch**(~~batchID~~)

**data**(~~featureID~~) ==> **feature**(~~featureID~~)

---

## ER Digram

![](http://i.imgur.com/rVYxH4H.png)