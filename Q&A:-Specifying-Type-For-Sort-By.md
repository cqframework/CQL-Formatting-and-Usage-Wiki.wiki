[[Questions and Answers|Questions-and-Answers]]

---

# Q&A - Specifying Type For Sort-By

## Question

We need to sort by the highest lab result for the day. We have attempted
"sort by result desc" which gives an error about not being able to resolve
the comparison operator.

```
  "Dabigatran Given" Given
    with "Lab CrCl and eGFR Test" Lab
      such that Lab.result during Given.relevantPeriod
    sort by result desc
```

## Answer

Because result can be different types, you would need to indicate which
type you want to use to do the sort, so:

```
  sort by (result as Quantity) desc
```
