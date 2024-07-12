### Force verification of mock object's expectations before it is destroyed
`Mock::VerifyAndClearExpectations(myModk);`

### Seg Fault / EXCEPTION_BREAKPOINT
If you execute a test binary with argument `--gtest_break_on_failure`, and a test case fails and then the process crashes (segmentation fault on Mac), that is intentional: it’s the implementation of the `break` upon the test failure.  In the case where I didn’t have this in mind, and debugged the crash, I could see assembly code (in GTest’s lib) that set a pointer to `0` and then immediately dereferenced it.