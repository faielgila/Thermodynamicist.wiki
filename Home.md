Welcome to the Thermodynamicist wiki!
Here you can find more readable information on how the software works and how to use it.

### Inputting Data
To avoid confusion, Thermodynamicist strictly follows a set of standard units, listed below.
  - *Temperature*; **[K]**
  - *Pressure* and *fugacity*; **[Pa]**
  - *Molar volume*; **[m³/mol]**
  - *Energy*, *work*, *heat*, *Gibbs/Helmholtz free energy*, and *chemical potential*; **[J]**
  - *Entropy*; **[J/K]**
  - *Time* and *duration*; **[s]**
  - *Molarity* (i.e. *molar concentration*); **[mol/L]**

Most input boxes will show the units in the box when no data is input yet.
Some inputs, such as the *frequency factor* for a chemical reaction, are unitless and are denoted with **[1]**.

Input _warnings_ are displayed with a yellow border and the (!) badge. Warnings are not simulation-critical, but are intended to point out potential unexpected behavior from your selected inputs. For example, if a chemical reaction is defined with no species, the simulation won't fail - however, since there are no species, no calculation is performed and all outputs will be 0 (essentially simulating what would happen if there were no reaction at all).

Input _errors_ are displayed with a red border and the (×) badge. Errors are critical, and attempting to run a simulation/calculation with an input error will cause an error dialog to pop up and cancel any calculation.

If you attempt to run a calculation with any errors or warnings present, a list of those messages will be displayed at the bottom of the page until the next calculation attempt. These messages will direct you to whichever inputs are causing said messages to appear.
need to be addressed before attempting another simulation, the software will display a list of all warnings and errors are the bottom of the page. Running the calculation again will reset the list and clear it if no more errors/warnings are present.