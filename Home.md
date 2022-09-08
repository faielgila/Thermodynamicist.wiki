Welcome to the Thermodynamicist wiki!
Here you can find more readable information on how the code works and how to use it.

### Things To Keep In Mind
* To avoid confusion, Thermodynamicist strictly follows a set of standard units, listed below.
  - *Temperature*; **[K]**
  - *Pressure* or *fugacity*; **[Pa]**
  - *Molar volume*; **[m³/mol]**
  - *Energy*, *work*, or *heat*; **[J]**
  - *Entropy* or *Gibbs/Helmholtz free energy*; **[J/K]**
* I am not a developer! I'm just a chemical engineering student with a brother who is, and I still find developing mathematical software such as this interesting. This has the obvious consequence that this code is not written for efficiency or speed, but is rather written to be as close to the explicit definitions and most intuitive methods of calculation; any deviation from those is so that the code is somewhat readable (assuming some knowledge of the terminology and theory).
* Corollary to that point: I do not necessarily have a long-term plan for how to implement everything I want to make this program capable of. As such, large portions of the code may be rewritten if needed, or worse: I'll end up bodging a solution on top. Thus is the dilemma of amateur scientific programming.
* ~~While there is currently no real user interface (as in, the only "interface" is two text blocks acting as a nice commandline output). I do plan on working to put together UI, but this is not my strongest area. I suspect this part will be the most difficult part of the project for myself.~~
* There is some amount of UI for this program (as of June 2022, temperature, pressure, and chemical species can be changed after compiling) but some things are hardcoded (i.e., set at runtime and only changed by editing the code) and are not yet available to change in the program itself. I am of course working on making more options available, such as changing the equation of state used, but as I've said before this is an amateur project and UI design is certainly not my strongest suit!