# How to - for the Python binding

### Make a domain periodic
A 3D grid of a domain 10*10*52 cm3, with cells of size 2*2*1 cm3 is created by

`N = 53  # z - resolution`

`s.createGrid([-5., -5., -53.], [5., 5., 0.], [5, 5, N], periodic = True)  # [cm] `

`s.initializeProblem()`

the optional third argument defines if the domain is periodic in x and y or not

### Make a domain periodic using the .input file

`[Soil.Grid]`

`UpperRight = 0.05 0.05 0`

`LowerLeft = -0.05 -0.05 -0.53`

`Cells = 10 10 53`

`Periodic = True`

First define the Periodic parameter in the .input File, then use the .input file by

`s = RichardsWrapper(RichardsSP())`

`s.initialize(["", "test.input"])`

`s.createGridFromInput("Soil")`

`s.initializeProblem()`