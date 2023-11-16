The two fitting functions, `gmaFit` for any vector and `gmaFitEeg` specifically for **EEGLAB** data, fit an initial guess of a **Gamma probability density function (PDF)** on the data’s nonnegative interval (NNI) with the largest area under the curve. This initial fit is then optimised using the **Grid Restrained Nelder-Mead Algoritm** (GRNMA; Bűrmen et al., 2006).
The procedure has multiple steps, given a data vector and a time window for the PDF’s mode, which qualifies a valid fit:

1. Find a nonnegative interval (NNI) of a minimum length (default: 20 data points) with the **largest area under the curve**, which intersects the time window with at least 50% of its width.
2. Add zeros before the first point of the NNI up to the first index in the data (the optional "zero-padding").
3. Estimate the parameters of a Gamma PDF (shape, rate and scaling) for the NNI, using close-form estimation (Ye & Chen, 2017). A qualified initial guess is indicated by a PDF mode inside the time window. 
4. Optimize the initial guess using the Grid Restrained Nelder-Mead Algorithm (Bűrmen et al., 2006).
5. Return a fit meeting the correlation and temporal criteria as an instance of the GmaResults class, which allows to access various parameters and error measures, when needed. 

The **zero-padding** of the PDF enhances the fit of components, which are close to the data segment limits. It also facilitates the comparison between temporal PDF parameters between EEG epochs.

## Limitations

The **precision** of the method is limited by the underlying Gamma PDF approximation, based on Lanczos (1964) algorithm which is computationally fast but may deviate from more accurate estimations given its relative error (below 2.0e-10). Nevertheless higher tolerances in the optimis****ation may yield slightly better results.

## References

Bűrmen, Á., Puhan, J., & Tuma, T. (2006). Grid Restrained Nelder-Mead Algorithm. Computational Optimization and Applications, 34(3), 359-375. https://doi.org/10.1007/s10589-005-3912-z

Kummer, K., Dummel, S., Bode, S., & Stahl, J. (2020). The gamma model analysis (GMA): Introducing a novel scoring method for the shape of components of the event-related potential. Journal of Neuroscience Methods, 335, 108622. https://doi.org/10.1016/j.jneumeth.2020.108622

Lanczos, C. (1964). A precision approximation of the gamma function. Journal of the Society for Industrial and Applied Mathematics, Series B: Numerical Analysis, 1(1), 86-96. https://doi.org/10.1137/070100

Ye, Z.-S., & Chen, N. (2017). Closed-Form Estimators for the Gamma Distribution Derived From Likelihood Equations. The American Statistician, 71(2), 177-181. https://doi.org/10.1080/00031305.2016.1209129