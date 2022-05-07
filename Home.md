# The GCD Configurator
* [The GCD Configurator](https://github.com/lbinter/gcd/wiki#the-gcd-configurator)
* [Plots](https://github.com/lbinter/gcd/wiki#plots)
* [Generating Mathematica](https://github.com/lbinter/gcd/wiki#generating-mathematica)
* [Automatic Plot Styles](https://github.com/lbinter/gcd/wiki#automatic-plot-styles)
* [GCD Example Files](https://github.com/lbinter/gcd/wiki#gcd-example-files)
<br><br>
### Screenshot of an GCD Configurator
![gcd-model](https://user-images.githubusercontent.com/100148373/167151521-3488c00c-5552-4919-8216-0488d42ee1b2.png)

## Transform Button
When editing or adding algebraic variables, agents, constraints and differential variables you will find a transform button.\
This transform button will format the given function string to a readable mathematica formatted string.\
It should be used every time the text field right of it is changed.
### Example

Before:

<img src="https://user-images.githubusercontent.com/100148373/167154987-a7d15a76-6b1b-4f29-8a80-a76400a500be.png" data-canonical-src="https://user-images.githubusercontent.com/100148373/167154987-a7d15a76-6b1b-4f29-8a80-a76400a500be.png" width="50%"/>

After:

<img src="https://user-images.githubusercontent.com/100148373/167154994-f6809fdc-9efa-41cd-8b87-45da7f2e300b.png" data-canonical-src="https://user-images.githubusercontent.com/100148373/167154994-f6809fdc-9efa-41cd-8b87-45da7f2e300b.png" width="50%"/>


## Algebraic variables
Algebraic variables are used to substitute variables in agent utility functions and constraint conditions.\
Warning: may not contain cyclic dependencies to other algebraic variables.\
Use transform button to format function to correct mathematica string.\
<img src="https://user-images.githubusercontent.com/100148373/167148960-8a5234dd-0396-4635-ae02-a25909a742bb.png" data-canonical-src="https://user-images.githubusercontent.com/100148373/167148960-8a5234dd-0396-4635-ae02-a25909a742bb.png" width="50%"/>

## Agents
```
Agent names should only contain capital letters.
```
<img src="https://user-images.githubusercontent.com/100148373/167150089-73561cef-3da3-4637-af68-005ea9cdfba2.png" data-canonical-src="https://user-images.githubusercontent.com/100148373/167150089-73561cef-3da3-4637-af68-005ea9cdfba2.png" width="50%"/>

### Utility function
```
Use transform button to format utility function to correct mathematica string.
```

## Constraint
<img src="https://user-images.githubusercontent.com/100148373/167150187-d23c179d-783a-407f-b837-c3ccef6ee7ef.png" data-canonical-src="https://user-images.githubusercontent.com/100148373/167150187-d23c179d-783a-407f-b837-c3ccef6ee7ef.png" width="50%"/>

```
Use transform button to format condition to correct mathematica string.
```

## Differential variables
For differential variables you can choose different initial conditions.

* Standard:
  - Constant for initial condition.
  - standard name prefilled: &lt;name&gt;0
  - start/min/max values must be filled
  - The following values are used to manipulate the plot
    - Start Value
    - Min Value
    - Max Value
* Function as initial condition.
  - enter function as initial condition and click transform
  - start/min/max values may not be filled
* Automatic initial condition.
  - initial condition and start/min/max values may not be filled
  - mathematica tries to find a possible initial condition within limits

<br>
<img src="https://user-images.githubusercontent.com/100148373/167150920-3366bc18-15b7-4625-aa25-1f3368f1ea5c.png" data-canonical-src="https://user-images.githubusercontent.com/100148373/167150920-3366bc18-15b7-4625-aa25-1f3368f1ea5c.png" width="50%"/>

## Parameters
The following values are used to manipulate the plot
 * Start Value
 * Min Value
 * Max Value

<img src="https://user-images.githubusercontent.com/100148373/167150966-a2e50375-1592-453f-aad6-e32873b85643.png" data-canonical-src="https://user-images.githubusercontent.com/100148373/167150966-a2e50375-1592-453f-aad6-e32873b85643.png" width="40%"/>

## Changeμ
The following values are used to manipulate the plot
 * Start Value
 * Min Value
 * Max Value

<img src="https://user-images.githubusercontent.com/100148373/167151220-10a4623e-61c4-4014-a1f7-c642b54b15c9.png" data-canonical-src="https://user-images.githubusercontent.com/100148373/167151220-10a4623e-61c4-4014-a1f7-c642b54b15c9.png" width="30%"/>

# Plots
To add a plot please enter a plot name in the right upper corner and click +.\
Add algebraic variables, agents or differential variables by clicking them from the upper choosing lists.\
If the checkbox is checked for an algebraic variable, all depending differential variables are also added to the plot.\
If the checkbox is checked for an agent, all depending algebraic variables and differential variables are also added to the plot.

![plot](https://user-images.githubusercontent.com/100148373/167151851-0a5f1deb-2c2f-4ada-a12f-9622abbee814.png)

# Generating Mathematica
To open the mathematica generation user interface click on the GCD button.\
If there are any problems detected within the model the warning tab will be automatically shown.\
If no problems are detected the mathematica tab is automatically selected.
<br><br>
To generate a mathematica file simply click on **generate ** for desired mathematica file (ndsolve, modelica or control file).\
The mathematica file will automatically opened after generation.
<br><br>
When the mathematica file is opened please use\
 **Evaluation -> Evaluate Notebook** \
to evaluate the program and display the plots.\
Please ensure that **Dynamic Updating Enabled** is checked.
<br><br>
<img src="https://user-images.githubusercontent.com/100148373/167262990-63c4aeb4-0cd0-497e-9983-4c32c5429da2.png" data-canonical-src="https://user-images.githubusercontent.com/100148373/167262990-63c4aeb4-0cd0-497e-9983-4c32c5429da2.png" width="50%"/>
<img src="https://user-images.githubusercontent.com/100148373/167264386-3d813ec1-5fd9-4dca-917e-225ca6bb96d1.png" data-canonical-src="https://user-images.githubusercontent.com/100148373/167264386-3d813ec1-5fd9-4dca-917e-225ca6bb96d1.png" width="50%"/>

# Automatic Plot Styles
Any edit / add mask containing a plot colour / thickness / line style field can have prefilled values from the global plot style list.\
They are matched by the algebraic variable / agent / differential variable name.\
The default values are displayed greyed out in the user interface. You can overwrite them as you wish.
<br><br>
<img src="https://user-images.githubusercontent.com/100148373/167263759-7f23fa11-a226-4135-891d-b885249bd3b5.png" data-canonical-src="https://user-images.githubusercontent.com/100148373/167263759-7f23fa11-a226-4135-891d-b885249bd3b5.png" width="50%"/>

# GCD Example Files
You can download example models from github: [GCD Examples](https://github.com/lbinter/gcd-examples)
