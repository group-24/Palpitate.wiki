THIS IS NOW OBSOLETE. Just keeping it in for historic record

<del>
## Database Schema
**data**(~~subjectID~~, ~~featureID~~, ~~batchID~~, ~~timeslice~~, featureValue) 

_Stores all the data_

The database is completely agnostic as to the semantics of time slice. The semantics of timeslice should be described in the batch table to give it semantics. For example if you don't want timeslicing you could say in 
batch(description) that all the data for this batch should have timeslicing set to 0. 

If you want to time slice every 5 seconds, timeslicing gives you the ability to do so. You can for example say that for a certain batch, bpm will have a data point  every 5 seconds. So timeslice value in this case can 
represent the start of the 5 second interval. so 0-4s would be timeslice=0, and 5-9 would be timeslice=5. The point is it doesn't matter for the database. You should know what timeslice means. The only important thing is

**semantics for timeslice inside a batch should be CONSISTENT**

**feature**(~~featureID~~, description)

_Feature description (for our reference only)_

This relation just holds all the possible features that can be stored in the data table.

**batch**(~~batchID~~, added, description)

_Batch when features were added, so we can have multiple versions of feature extraction in the same database_

A batch is our whole dataset preprocessed with certain parameters. For example if we have a certain set of features from openSMILE for a certain timeslice, that is a batch. If we change the timeslice or how we generate features, that is a different batch.

Different datasets can also be represented with different batches. Or perhaps if we do vowels vs. natural speech.

**data**(~~batchID~~) ==> **batch**(~~batchID~~)

**data**(~~featureID~~) ==> **feature**(~~featureID~~)

(~~primary key~~) means primary key

---

## ER Digram

![](http://i.imgur.com/rVYxH4H.png)
</del>