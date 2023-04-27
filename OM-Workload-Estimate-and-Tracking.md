We need to adapt our C++ OMs for the new Clang-based C++ frontend. This page tracks the progress of OM fixes - number of issues/PRs for each OM.  

## Get LOCs for all OMs in descending order: 
In src/cpp/library run the following commands: 
```
find . -name "*" -type f -not -path "./Qt/*" -not -path "./boost/*" -exec wc -l {} \; > file.txt
awk '{print $NF,$0}' file.txt | sort -nr -k2 | cut -d' ' -f2- > output.txt
sed 's/ \+/,/g' output.txt > output.csv
```

## Workload estimate and progress tracking: 
|LOC|OM file name|Status|Remarks|Number of Issues Logged|Number of PRs (fixes)|
|---|---|---|---|---|---|
|2845|./string|||||
|2300|./algorithm|||||
|1879|./map|||||
|1541|./list|||||
|1190|./set|||||
|718|./deque|||||
|716|./vector|||||
|486|./cctype|||||
|454|./locale|||||
|378|./ios|||||
|369|./iterator|||||
|346|./functional|||||
|324|./cstring|||||
|281|./valarray|||||
|243|./cmath|||||
|242|./istream|||||
|212|./tags|||||
|197|./fstream|||||
|167|./cstdlib|||||
|160|./sstream|||||
|151|./queue|||||
|135|./ostream|||||
|132|./memory|||||
|125|./stdexcept|||||
|123|./cstdio|||||
|115|./exception|||||
|110|./streambuf|||||
|106|./numeric|||||
|97|./complex|||||
|85|./stack|||||
|80|./bitset|||||
|67|./ctime|||||
|66|./output.txt|||||
|66|./output.csv|||||
|64|./utility|||||
|63|./limits|||||
|59|./typeinfo|||||
|53|./new|||||
|45|./csignal|||||
|40|./systemc/communication/sc_signal_ports.h|||||
|35|./systemc.h|||||
|35|./ciso646|||||
|34|./float.h|||||
|33|./systemc/kernel/sc_module.h|||||
|31|./systemc/communication/sc_signal.h|||||
|30|./iostream|||||
|29|./cstdarg|||||
|28|./definitions.h|||||
|27|./systemc/kernel/sc_sensitive.h|||||
|27|./csetjmp|||||
|23|./clocale|||||
|20|./iomanip|||||
|20|./cassert|||||
|19|./pair|||||
|16|./cfloat|||||
|15|./climits|||||
|15|./cerrno|||||
|13|./libstl.cpp|||||
|12|./systemc/communication/sc_clock.h|||||
|10|./file.txt|||||
|9|./OM_compiler_defs.h|||||
|8|./systemc/kernel/sc_wait.h|||||
|6|./unistd.h|||||
|1|./.vimrc_local.vim|||||
|1|./string.h|||||
|1|./stdlib.h|||||
|1|./stdio.h|||||
|1|./cstddef|||||
|0|./file.csv|||||





