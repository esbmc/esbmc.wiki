The new clang-based frontend is under development. We are currently working to pass the benchmark `regression/esbmc-cpp/cpp` which contains 367 test cases. Please see development tracking below: 

# Development Tracking: 
The stats are generated using the following command: 

To generate stats about error signatures: 
```
egrep "Assertion|ERROR" * -rn | egrep -v "//" | egrep "ERROR.*" -o | sort | uniq -c
```

To generate stats about passes: 
```
egrep "VERIFICATION FAILED|VERIFICATION SUCCESSFUL" * -rn | rev | cut -d ':' -f 1 | rev | sort | uniq -c
```

## 04 Aug 2022 - Passing rate: 23/367

The corresponding CI job can be found here: https://github.com/kunjsong01/esbmc/actions/runs/2798993124

Error signatures:
```
   3 ERROR
   2 ERROR: Can't resolve type symbol maintag-mycontainer at symbol squashing time
   1 ERROR: Can't resolve type symbol maintag-mypair at symbol squashing time
   1 ERROR: Can't resolve type symbol maintag-mysequence at symbol squashing time
   3 ERROR: ERROR: PARSING ERROR
   5 ERROR: Message from unrecognized k-induction child process
 182 ERROR: PARSING ERROR
 161 ERROR: inheritance is not supported in get_struct_union_class_methods
```
Passes:
```
egrep "VERIFICATION FAILED|VERIFICATION SUCCESSFUL" * -rn | rev | cut -d ':' -f 1 | rev | sort | uniq -c
   8 VERIFICATION FAILED
  15 VERIFICATION SUCCESSFUL
```

TODOs (from high to low priority):
1. Add support for string (Milestone 3: benchmark to be used `regression/esbmc-cpp/string`)
2. Fix PARSING ERRORs in opertional model
3. Add support for stream (Milestone 4: benchmark to be used `regression/esbmc-cpp/stream`)
4. If still have time, add support for inheritance  (Milestone 6: benchmark to be used `regression/esbmc-cpp/inheritance`)
