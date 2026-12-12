# Lab 02 Report

## Task 4: Tuning results

**Table 2.1** Validation macro F1 for three settings per model.

| model  | setting          | validation macro F1 |
|--------|------------------|---------------------|
| logreg | C = 0.1          | 0.709               |
| logreg | C = 1            | 0.713               |
| logreg | C = 10           | 0.711               |
| forest | max_depth = None | 0.714               |
| forest | max_depth = 20   | 0.726               |
| forest | max_depth = 30   | 0.714               |

Both models got the same budget (three settings each), scored on the validation set only. The best settings were C = 1 for logistic regression (0.713) and max_depth = 20 for the random forest (0.726), so the forest was the validation winner.

## Task 6: Interpretation

1. I would trust the random forest with max_depth = 20 for an early-warning system because it had the highest validation macro F1 0.726 vs 0.713 and it also won in 5 fold cross validation 0.720 ± 0.022 vs 0.702 ± 0.008.
2. It struggles most with the Enrolled class: recall is only 0.560 and precision 0.473 on the test set, compared with 0.704 recall for Dropout and 0.851 for Graduate and the confusion matrix shows that only 89 of 159 Enrolled students were identified correct with 40 predicted as Graduate and 30 as Dropout.
3. One deployment risk is that the model misses about 30% of real dropouts it is about 84 of 284 in the test set  including 37 predicted as Graduate, so these students would not be flagged for support.

## Reflection

1. It could help school council/faculty to find students at risk of dropping out early so they can offer support such as tutoring or financial aid. Students who are wrongly flagged could be stigmatized, and students the model misses would get no help at all.
2. I would need student records such as grades, attendance, and financial or family information. I would get permission through the school's data office, with informed consent a data privacy agreement and anonymized data.
3. I would not deploy the model then I would first find out why the gap exists data, features, or labels, compare errors across student groups then try to fix it, and keep humans reviewing the predictions before anyone is affected.