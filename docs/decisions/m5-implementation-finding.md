# Module 5 Implementation Finding

## Finding: Migrating the Answer Checker into Flask

The Flask implementation confirmed that the Answer Checker business logic from Module 4 could be reused without rewriting the two-attempt rule.
Flask handles the web requests and displays the practice form. The business logic in `dataman/logic.py` checks answers and determines when practice is finished. The storage layer in `dataman/store.py` saves attempts in a JSON file.

## Testing Evidence
I tested two complete practice scenarios.

**Test 1: Successful second attempt**
- First answer: 55
- Result: Incorrect. One more attempt was allowed.
- Second answer: 56
- Result: Correct. Practice was completed.
- Both attempts appeared in the practice report.

**Test 2: Two incorrect attempts**
- First answer: 50
- Result: Incorrect. One more attempt was allowed.
- Second answer: 60
- Result: The correct answer, 56, was revealed.
- The practice report recorded the two misses.

Both tests demonstrated that the two-attempt rule worked in Flask.

## Implementation Evaluation
The migration demonstrated that the business logic, Flask interface, and data storage could remain separate. The JSON storage allowed practice attempts to remain available in the report.
One implementation issue identified during development was that the original report route did not match the arguments expected by `curator_report()`. I corrected the route and report template to match the existing business logic.
