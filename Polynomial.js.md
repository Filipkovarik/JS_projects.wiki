#`AdvMath`
`AdvMath` is the main object of the library.
##_`function`_` AdvMath.Cartez(`_`Arraylike`_`array1, `_`Arraylike`_` array2)`
Returns a [cartesian product](https://en.wikipedia.org/wiki/Cartesian_product) of its two arguments provided that they have a `length` property.
##_`function`_` AdvMath.Monomial`
###`AdvMath.Monomial(`_`string`_` textform)`
Calls [`AdvMath.Monomial.parse(`_`string`_` textform)`](#advmathmonomialparsestringtextform) with the provided string.
###__`new`__` AdvMath.Monomial(`_`AdvMath.Monomial`_`monomial)`
Returns a new `AdvMath.Monomial` which has its coeffient `coef` and variables in their respective powers `memb` set identical to the provided monomial.
###__`new`__` AdvMath.Monomial(`_`number`_` coef, `_`Object`_` memb)`
Creates a new `AdvMath.Monomial` representing a [monomial](https://en.wikipedia.org/wiki/Monomial) with a coefficient of `coef` and variables in their respective powers as key-value pairs of `memb`;  
e.g. __`new`__` AdvMath.Monomial(-1, { a: 3 , b: -2 } )` represents -a³b⁻²
###`AdvMath.Monomial.parse(`_`string`_`textform)`
Parses a monomial from the string `textform`.  
Example strings: `3`, `-2*x^2`,`5*x^-4*y`