After running following the instructions provided [here](https://github.com/esbmc/esbmc/wiki/Benchexec) to obtain two .csv files containing the results of two runs of ESBMC on SV-COMP benchmarks, do the following to obtain an analysis of the results:

Obtain the script `analyze_esbmc_results` located in `esbmc/scripts/competitions/results_analysis/` and run the command:

`python analyze_esbmc_results file1.csv file2.csv`

The script will print an analysis of the runs and exit. 