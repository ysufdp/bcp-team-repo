# Lab 02: Answers

## Task 1: Is the dataset imbalanced? Which class matters most?

Our group described it as semi-imbalanced as the rate/count for the graduates versus the dropout target and enrolled have a noticeable gap which makes the dataset semi-imbalanced. The class that matters most for a dropout early-warning system would obviously be the dropout class as it can be used to record important data that can be used as a metric for basing if a student would dropout or not and to also provide a much more detailed information about the questions what, why, and how, which could contribute to a much more accurate testing.

## TUNING TABLE

grid = {
    "logreg": ("clf__C", [0.1, 1, 10]),
    "forest": ("clf__max_depth", [None, 20, 30]),
}

rows, fitted = [], {}
for name, (param, values) in grid.items():
    for v in values:
        m = clone(models[name]).set_params(**{param: v}).fit(X_train, y_train)
        f1 = f1_score(y_val, m.predict(X_val), average="macro")
        rows.append({"model": name, "setting": f"{param.split('__')[1]} = {v}",
                     "validation macro F1": round(f1, 3)})
        fitted[(name, v)] = (m, f1)

tuning = pd.DataFrame(rows)
tuning

# Best setting per model, then the overall validation winner
for name, (param, values) in grid.items():
    best_v = max(values, key=lambda v: fitted[(name, v)][1])
    models[name] = fitted[(name, best_v)][0]
    print(f"{name}: best {param.split('__')[1]} = {best_v}, "
          f"validation macro F1 = {fitted[(name, best_v)][1]:.3f}")

winner = max(models, key=lambda n: f1_score(y_val, models[n].predict(X_val), average="macro"))
print("\nValidation winner:", winner)


## Task 6: Interpret

1. **Which model would I trust most for an early warning system?** The random forest (max_depth = 20). It had the best validation macro F1 (0.726), the best 5-fold CV score (0.720 vs 0.702 for logistic regression), and a test macro F1 of 0.704.

2. **Which class does it struggle with?** Enrolled is the weakest class: recall is 0.560 (89 of 159 correct), precision is 0.473, and F1 is 0.513. The confusion matrix shows 30 Enrolled students were predicted as Dropout and 40 as Graduate. Dropout recall is also only 0.704: 200 of 284 dropouts were caught, while 47 were predicted as Enrolled and 37 as Graduate, so 84 real dropouts (about 30%) were missed.

3. **One deployment risk:** About 3 in 10 dropouts would not be flagged and would get no support. The model is also trained on one institution's past data, so its accuracy may drop for a different school or a new cohort.

## Extension: Does the winner change?

No. The forest still wins with macro F1 0.720 ± 0.022 against logistic regression's 0.702 ± 0.008. The forest's score varies more across folds, and the gap (0.018) is about the same size as that variation, so the forest is slightly better but not by a large margin.

## Reflection questions

1. **Where could this help, and who would be harmed by its errors?**
   This would help mainly at schools and colleges to monitor students with their performance. By using this system, administrators could find students at risk of dropout to give them help either it be tutoring, counseling if with regards to emotional and mental impacts, or financial aid. Students who are wrongly flagged may experience either a positive side because professors might help them or in the negative side, the student may experience bullying if found flagged for dropping out.

2. **What non-public data would I need, and how would I get permission?**
   I would need real student records from the school, such as grades, attendance, finances, and family background. I would get permission through the school administration or an ethics board, with student and parent consent where needed, and I would anonymize the data and follow data privacy laws (in the Philippines, the Data Privacy Act).

3. **If recall for one class were much lower for one group of students, what would I do before deploying?**
   Check the model's errors per group to find out what went wrong to fix it earlier on for a much more better performance at deployment. After finding out the errors or data that needs to be rebalanced, I would fix it and rebalance accordingly per group for a better result and would still also incorporate human decision making for lesser incorrect flags.
