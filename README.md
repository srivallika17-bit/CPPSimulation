# Compound Poisson Process Simulator (R Shiny)

This repository contains an interactive **R Shiny application** that simulates a **Compound Poisson Process** with exponential jump sizes. The app generates sample paths, computes the distribution of ( S(t_0) ), and compares empirical statistics with theoretical values.

## 📌 Features

* Simulates the process
  ( S(t) = \sum_{i=1}^{N(t)} X_i )
  where ( N(t) ) is Poisson and ( X_i \sim \text{Exp}(\beta) )
* Interactive controls for λ, β, time horizon, (t_0), and number of simulations
* Sample path visualization using step plots
* Histogram of ( S(t_0) ) with theoretical mean/variance overlay
* Displays empirical vs theoretical summary statistics

## How to Run

Clone the repository and run:

```r
shiny::runApp()
```

Or open the `app.R` file in RStudio and click **Run App**.

##  Purpose

This tool helps users understand:

* Compound Poisson Processes
* Jump processes and stochastic modeling
* Monte Carlo simulation concepts
* Difference between empirical and theoretical results

##  File Structure

* `app.R` – Main Shiny application
* `README.md` – Documentation

## 🛠 Requirements

* R
* Shiny package

Install Shiny if needed:

```r
install.packages("shiny")
```

---



