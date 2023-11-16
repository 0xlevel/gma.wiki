This implementation strives for high usability, extensibility and a reasonable amount of safety, while the lower-hierarchy functions were optimised for high performance. GMA can run in a parallel computing setup (MATLAB Parallel Computing Toolbox).

The main functions provide
- a high degree of customisability using parameters
- checks against invalid user inputs or errors 
- user feedback and logs (can be disabled)
- a detailed documentation (MATLAB `help`)

### Reproducibility and versatility

Since the GMA results are encapsulated in a (`GmaResults`) class instance together with the original data and all input parameters the analyses can be saved as mat-files and be re-invoked later. Thus, the results are documented, reproducible and the process can even be run again with altered settings.