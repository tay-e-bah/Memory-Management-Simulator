# Memory Management Simulator – Test Cases

## 1. Algorithm Testing

| Test ID | Reference String | Frames | FIFO Faults | LRU Faults | Optimal Faults | Clock Faults |
|---|---|---:|---:|---:|---:|---:|
| TC-01 | 7 0 1 2 0 3 0 4 2 3 0 3 2 | 3 | 10 | 9 | 7 | 9 |
| TC-02 | 1 1 1 1 1 | 3 | 1 | 1 | 1 | 1 |
| TC-03 | 1 2 3 4 | 3 | 4 | 4 | 4 | 4 |
| TC-04 | 1 2 3 1 2 3 | 3 | 3 | 3 | 3 | 3 |

## 2. Invalid Input Testing

| Test ID | Input | Expected Behavior |
|---|---|---|
| TC-05 | Frame count = 0 | Reject invalid frame count |
| TC-06 | Frame count = 11 | Reject invalid frame count |
| TC-07 | Negative page number | Reject invalid page input |
| TC-08 | Alphabetic input | Display an error or request valid input |
| TC-09 | Invalid file path | Display an appropriate error |

## 3. Test Execution Status

All test cases must be executed before their status is updated.

| Test ID | Actual Result | Status |
|---|---|---|
| TC-01 | Pending | Pending |
| TC-02 | Pending | Pending |
| TC-03 | Pending | Pending |
| TC-04 | Pending | Pending |
| TC-05 | Pending | Pending |
| TC-06 | Pending | Pending |
| TC-07 | Pending | Pending |
| TC-08 | Pending | Pending |
| TC-09 | Pending | Pending |

## 4. Testing Notes

A test case is considered passed when the actual output matches the expected result or behavior. Any mismatch should be investigated and corrected before marking the test as passed.