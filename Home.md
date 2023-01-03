Welcome to the Thermodynamicist wiki!
Here you can find more readable information on how the code works and how to use it.

### Things To Keep In Mind
* To avoid confusion, Thermodynamicist strictly follows a set of standard units, listed below.
  - *Temperature*; **[K]**
  - *Pressure* or *fugacity*; **[Pa]**
  - *Molar volume*; **[m³/mol]**
  - *Energy*, *work*, or *heat*; **[J]**
  - *Entropy* or *Gibbs/Helmholtz free energy*; **[J/K]**
* I am not a developer! I'm just a chemical engineering student who finds developing mathematical software such as this interesting. This has the obvious consequence that this code is not written for efficiency or speed, but is rather written to be as close to the explicit definitions and most intuitive methods of calculation; any deviation from those is so that the code is somewhat readable (assuming some knowledge of the terminology and theory).
* Corollary to that point: I do not necessarily have a long-term plan for how to implement everything I want to make this program capable of. As such, large portions of the code may be rewritten if needed, or worse: I'll end up bodging a solution on top. Thus is the dilemma of amateur scientific programming.
* There is a reasonable user-interface for this software with some dynamic input from the user, but some things are still hardcoded (i.e., set at runtime and only changed by editing the code) and are not yet available. I am of course working on making more options available, but as I've said before this is an amateur project and UI design is certainly not my strongest suit.