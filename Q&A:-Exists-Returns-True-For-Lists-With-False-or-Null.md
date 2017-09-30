[[Questions and Answers|Questions-and-Answers]]

---

# Q&A - Exists Returns True For Lists With False or Null

## Question

All test cases are triggering the denominator exception through the 
"Atrioventricular Block without Cardiac Pacer" definition by triggering 
its "And Not exists" expressions even when an Atrioventricular Block does 
not exist in the test case.

## Answer

The "Atrioventricular Block without Cardiac Pacer" returns "true" or
"false". In this case, it is returning "false". When calling an "exists" on
something that returns "false", you will always get a true result back.
