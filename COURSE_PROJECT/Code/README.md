Commands


1. CHECK CUDA COMPILER
   
nvcc --version


3. CHECK PROJECT FILES

Get-ChildItem


3. BUILD THE CUDA PROJECT

.\build.ps1


4. RUN THE CUDA PROJECT

.\run.ps1


5. RUN THE EVIDENCE / TEST WORKFLOW

.\run_evidence.ps1


6. RUN THE GENERATED EXECUTABLE DIRECTLY

.\bin\warp_reductions.exe


7. GENERATE PERFORMANCE GRAPHS

python .\generate_graphs.py


8. CHECK BENCHMARK RESULTS

Import-Csv .\results\performance.csv


9. CHECK GENERATED GRAPH FILES
10. 
Get-ChildItem .\report\graphs

Expected graph filenames from the project notes:

softmax_comparison.png
layernorm_comparison.png
warp_speedup.png
overall_performance.png


10. CHECK OUTPUT / EVIDENCE FILES

Get-ChildItem .\results
Get-ChildItem .\report\evidence

