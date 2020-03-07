On this page we describe how to recreate the numerical examples in the working party's papers.

### Example data
The example data is in the folder [ExampleData](https://github.com/robertmscarth/stochastic-reserving-wp/tree/master/ExampleData). There are two example data sets called "Example 1" and "Example 2", this is indicated in the filename. The relevant files are:
 * Example1.csv<br>
   This contains the claims triangle data for example 1
 * Example1_PriorUltimate.csv<br>
   This contains the prior ultimate estimates for example 1
 * Example2_Incurred.csv<br>
   This contains the incurred claims triangle data for example 2
 * Example_Paid.csv<br>
   This contains the paid claims triangle data for example 2
 * Example2_PriorUltimate.csv<br>
   This contains the prior ultimate estimates for example 2

### Excel workbooks
The excel workbooks that implement the bootstrap for the various models are in the folder [Bootstrapping/Excel](https://github.com/robertmscarth/stochastic-reserving-wp/tree/master/Bootstrapping/Excel). Also in this folder are files containing pre-simulated random numbers; these were used to create the numerical examples shown in the paper [A Practitioner's Introduction to Stochastic Reserving: The One-Year View](https://github.com/robertmscarth/stochastic-reserving-wp/blob/master/Paper/Paper2/A%20Practitioners%20Introduction%20-%20One%20Year%20View.pdf).

The files implementing the bootstrap for the various models are:
 * Bootstrapping AMW-BF (Const)
 * Bootstrapping AMW-BF (Var)
 * Bootstrapping Mack
 * Bootstrapping ODP (Const)
 * Bootstrapping ODP (Var)

The following two files contain the pre-simulated random numbers for simulating the residuals:
 * Mack Simulated Residuals
 * ODP Simulated Residuals

The following file contains the pre-simulated random numbers for simulating the prior ultimate claims:
 * AMWBF Simulated Uniforms For Pseudo Ultimate

The following file can be used to create tables and graphs summarising the simulated output:
 * Summariser

### How to run the excel workbooks
We give a step-by-step guide to producing the Mack results for Example 1. The method is similar for the other models and methods, we describe any differences at the end.

1. Open the file "Bootstrapping Mack.xlsb"
2. Open the file "ExampleData/Example1.csv"
3. Copy the data from "Example1.csv" to the sheet "Data" of "Bootstrapping Mack.xlsb". Do not overwrite the lookup formulas in column F
4. Open the file "Mack Simulated Residuals.csv"
5. Copy the data from "Mack Simulated Residuals.csv" to the sheet "Simulated Residuals" of "Bootstrapping Mack.xlsb". Copy from row 2, and paste into row 4.
6. In "Bootstrapping Mack.xlsb" go to the sheet "Simulated Results". Make sure that the number of simulations in A2 is set to 10000. Press the button labelled "Simulate". The code will likely take a minute or two to run, depending on how powerful your computer is. Once it is run the rows 13 to 10012 will contain the simulated output. See the subsection below for how to create a summary of the output.

 * For the ODP or AMW-BF models instead of using "Mack Simulated Residuals.csv" use "ODP Simulated Residuals.csv".
 * For the AMW-BF models before step 6 above do the following:
1. Open the file "Example1_PriorUltimate.csv"
2. Copy the data from "Example1_PriorUltimate.csv" to the sheet "Data" of "Bootstrapping AMW-BF (Var).xlsb". Paste the prior ultimates into the columns H:K.
3. Open the file "AMWBF Simulated Uniforms For Pseudo Ultimate.csv".
4. Copy the data from "AMWBF Simulated Uniforms For Pseudo Ultimate.csv" to the sheet "Uniforms" of "Bootstrapping AMW-BF (Var).xlsb"

### Summarising the output
1. Open the file "Summarised.xlsb"
2. Copy the simulated output from the sheet "Simulated Results" of the bootstrap workbook to the sheet "Simulated Results" of the workbook "Summarised.xlsb". Copy row 13 down and paste into row 20 down.
3. On the sheet "Simulated Results" of the workbook "Summarised.xlsb" copy the formulas in EQ20:GB20 down for as many rows as there is simulated output, that you just pasted into the sheet in step 2.
4. The sheet "Summary" shows various tables summarising the output. The sheet "Graphs" shows various tables and graphs summarising the output, and the sheet "PDF_Graph" shows the graphs of the PDF of the total CDR, and ultimate claims.


