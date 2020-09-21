Many useful optimizations are "specific" in the sense that they are tied to particular standard operators. The original plan for these has been to inline them aggressively and then cull branches based on type inference etc. Unfortunately experience has shown that the resultant code size increase is nontrivial and degrades both compile and run time performance. Also, some optimizations do not make sense in this framework, e.g. if there are infinitely many possible "branches"; this is the case with constant folding related optimizations for example.

Cleavir should probably have a way of enabling clients to define and use these kinds of optimizations, while of course not requiring anything. I don't know what way that is right now. In SBCL, the general operator is `deftransform`; this rewrites a function call by returning a lambda expression, which is compiled into a function, and then that function replaces the call's original callee. This would violate HIR's environment-independence and result in AST compilation while HIR has already been produced, so I would like to avoid it if at all possible, but I'm not sure what could replace it in general short of writing code to produce HIR manually, which is unpleasant to do. In some (most?) cases the function is essentially static, though, in which case it could just be defined in the environment (examples below).

## Types and Classes

### coerce

If given a constant type, which is almost certainly the usual case, can avoid doing any kind of parsing or dispatch of the type at runtime. (This mostly precludes it being sensitive to type redefinitions, but most types used with `coerce` are standard and immutable anyway.)

For `function`, `float` etc., `complex` etc., and `character`, the coercion is "static" in the above sense, e.g. you could rewrite `(coerce x 'character)` as `(character x)` rather than custom generating code.

This is also true of sequence types, except that "An error of type type-error should be signaled if result-type specifies the number of elements and object is of a different length." which rather complicates things. This could possibly be dealt with by rewriting into a call that takes the type's sequence length as an argument rather than generating custom code.

Like most functions taking a type specifier as an argument, this kind of optimization can _mostly_ be done by a compiler macro, except that that makes it difficult to use constant propagation rather than just looking for literal constants. It might be permissible to rely on only dealing with literals, but it doesn't sit well with me, as macro code can sometimes involve `(let ((#:gensym '...)) (coerce ... #:gensym))` looking things, and I don't like the idea of programmers having to keep a quirk of the compiler in mind.

### subtypep

It is possible that clients will have an internal representation of types to facilitate analysis of them, so that `(subtypep x y)` is along the lines of `(%subtypep (parse-type x) (parse-type y))`. In that case it could be nice to constant-fold the `parse-type` operation when one of the arguments to `subtypep` is constant, which I think is reasonably common. There are concerns with type redefinition implicated.

### typep

If the type is a constant, which is pretty usual, it could be parsed at compile time, as with `subtypep`, and the operation to test the type computed at compile time.

`typep` is obviously closely related to type inference in two senses: First, type inference can be made aware of branches on `typep` and use that information accordingly; second, inferred type information can simplify type tests. For example, if `x` is known to be a fixnum, `(typep x '(integer M N))` can just be a range test without actually looking at the type. This latter optimization might still be doable with upfront inlining. SBCL seems to delay `typep` code generation until very late in the compilation process in order to make use of type information, but again, I would like to avoid compiling any more Lisp code after the AST has been produced.

## Data and Control Flow

### funcall

A client will likely rewrite `(funcall x ...)` into `(cleavir-primop:funcall (resolve-function-designator x) ...)` via simple means like compiler macros, so optimizations of `funcall` kind of come down to optimizations of whatever `resolve-function-designator` operator a client has. Possibly this will be defined something along the lines of `(defun resolve-function-designator (fdesignator) (etypecase fdesignator (function fdesignator) (symbol (fdefinition fdesignator))))`. It's possible for type inference or to be relevant, or just constant propagation e.g. for `(funcall #'(setf ...) ...)` which is quite common. Upfront inlining could work here.

### eq

If the two arguments can have their types inferred and are disjoint, the test can be eliminated. This is a case where inlining is probably not the way to go, as even with standard types there is obviously a combinatorial explosion of possibilities.