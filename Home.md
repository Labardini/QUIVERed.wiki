# Welcome to the QUIVERed wiki!

We ([Severin Barmeier](https://sites.google.com/view/severin-barmeier), [Daniel Labardini Fragoso](https://www.matem.unam.mx/~labardini/)) are developing a visual cross-platform applet for reduction systems for quivers with relations. This may be used as an efficient tool to study deformations of path algebras of quivers with relations / finitely generated algebras, which naturally appear throughout representation theory, algebraic geometry, singularity theory and mathematical physics.

![QUIVERed](https://github.com/Labardini/QUIVERed/blob/main/reductionsystemsapp.gif)

### Features implemented

* draw quivers
* drag vertices
* choose whether to read paths from left to right, or from right to left
* delete arrows (click on a single arrow press the <kbd>Delete</kbd> key)
* record paths by selecting composable arrows one-by-one (mouseclick) and hitting <kbd>Enter</kbd>
* select paths with coefficients to form relations
* delete selected paths

### Next features to be implemented
* delete vertices
* record lazy paths to be used in relations
* form relations with coefficients
* create reduction systems and check the diamond condition

### Future features

* compute a basis for the quotient path algebra $A = \Bbbk Q / I$ (if finite-dimensional)
* compute Hochschild cohomology groups $\mathrm{HH}^* (A, A)$ (via reduction systems)
* determine associative deformations of the quotient path algebra $\Bbbk Q / I$
* interface/export to [GAP/QPA](https://folk.ntnu.no/oyvinso/QPA/qpa/doc/chap0.html) and [Magma](http://magma.maths.usyd.edu.au/magma/) to study further properties of the algebras
* implement mutations of representations
* make the app executable within a web browser

### Improvements for user experience

* highlight recorded paths or paths used to form relations as they are selected
* redesign parts of graphical user interface using docks for easy rescaling/rearranging of elements
* save/load quiver to/from external files
* select multiple vertices / arrows for deletion
* create a window icon