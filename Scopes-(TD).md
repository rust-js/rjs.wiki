The Scope system is the mechanism rjs uses to implement closures, `with` and `eval`.

# Introduction

JavaScript supports closures. A closure is a (list of) variables that a function references from another function.

```js
function f() {
  var a = 1;
  function g() {
    a += 1;
  }
  g();
  assert(a == 2);
}
```

In the example above, `g` reverences `a` from `f`. To implement this functionality, `f` creates a closure which contains `a` and passes that closure to `g`.

# `with` and `eval`

Beyond normal closures, JavaScript supports `with` and `eval`.

## `with`

`with` is a statement that allows the properties of an object to be used as local variables. To implement this functionality, rjs creates a scope that contains a reference to the object passed to the `with` statement. Resolving variables will then use that scope to find local variables.

```js
function f() {
  var o = { a: 1 };
  with (o) {
    assert(a == 1);
  }
}
```

In the example above, the object passed to `with` is used to resolve local variables against. Because of this, `a` will resolve to the `a` property of `o`.

## `eval`

`eval` is a JavaScript function that allows code to be passed as a string and executed. `eval` implements variable resolving in that it has access to the lexical scope in which it was executed.

```js
function f() {
  eval('var a = 1;');
  assert(a == 1);
}
```

In the example above, `eval` creates a new local variable `a` in the lexical scope of `f`. Because of this, after the `eval` function completes, a new local variable has been introduced.

# Thick and thin scopes

Rjs supports two kinds of scopes: thick and thin scopes. Thick scopes are full scopes that use objects (JavaScript hash tables) to implement their functionality. These are used to implement `with` and `eval`. Thin scopes are optimized scopes that implement closures when `with` and `eval` are not in play.

The `JsScope` struct implements closures in rjs. The `JsScope` struct is implemented using a flat array of `JsValue` instances. Some indexes into this array have special meaning:

* `[0]`: The parent `JsScope` if there is one; `JsUndefined` otherwise. This is used to link one scope to another;
* `[1]`: The object for the current scope; `JsUndefined` otherwise. This is used to implement thick scopes and references either the object passed to the `with` statement or the object that implements the lexical scope;
* `[2..]`: Slots for local variables for normal closures.

Think scopes have the first index set to the parent scope, if there is one; the second index empty and use the remainder to implement slots for lifted (closed over) variables. Thick scopes have the first index set to the parent scope, if there is one; the second index set to the `with` object or the lexical scope and always have just these two entries. Thick scopes always end in the global scope. This is a `JsScope` instance that has `parent` set to `null` and has the global object as the current scope.

Thin scopes are far better optimized then thick scopes. When a variable resolves to a thin scope, it resolves to an index into a simple array. This isn't even a full JavaScript array, but a raw array. Thick scopes on the other hand are implemented using hash tables and require a lookup to find a variable. Even worse, when a variable is resolved against a thin scope with multiple levels, it is known at what level the lifted variable is located, so the lookup of the specific scope the lifted variable is in can be cached. With thick scopes, the algorithm needs to dynamically recurse over the `parent` field until it finds a matching scope. Because of this, thick scopes are only used when absolutely necessary, i.e. only when `with` and `eval` are in play.

# Resolving variables

The are four modes in which a variable is implemented:

* Local: A simple local variable that is placed on the stack;
* Lifted: A variable that resolves to a thin scope. This resolves to the depth at which the scope is located and an index into the scope;
* Global: A property on the global object;
* Scoped: A property on a thick scope.

The local resolver implements the algorithm that detects the mode of a variable. The local resolver has two tasks:

* Detect the mode of a specific variable;
* Detect the scope mode of a function.

There are three types of blocks that local resolver work with:

* Function blocks form a root where variables are allocated;
* Catch blocks introduce a new lexical scope for the exception variable;
* `with` blocks introduce a new lexical scope for the object passed to the `with` statement.

Note that ES6 introduces a fourth block for `let` variables. This currently is not implemented in rjs.

The algorithm above has the concept of blocks and scopes. Blocks are the three different types of blocks described above. Scopes are functions. However, the global scope is an exception to this. In the global scope, `catch` and `with` blocks behave as they were part of a function. However, the function block is not part of the global scope. So, when the below algorithm references a scope, this is either a function or the global scope except for the actual global scope (so nested `catch` or `with` blocks).

The algorithm the local resolver implements works as follows:

* Global variables always have the global mode; otherwise
* If the current scope has an `eval` call or a `with` statement, it is marked as building a thick scope. All parent scopes are also marked as building a thick scope to ensure that the complete chain is built;
* For every variable, iterate over all blocks and find the variable;
  * If the variable resolves to a block in the current scope, it's a local variable;
  * If the variable resolved to a block in a higher scope:
    * If the scope is the global scope, the variable has the global mode;
    * If the scope is marked as building a thick scope, the variable is a scoped variable and the current scope is marked as taking a thick scope. All intermediate levels are marked as building and taking a thick scope;
    * Otherwise the variable is a lifted variable, the scope the variable is resolved against is marked as building a thin scope and the current scope is marked as taking a thin scope. All intermediate levels are marked as building and taking a thin scope;
* At the end of a scope, a check is done to see whether the scope builds a thick scope. If so, a second pass is done over all first level nested scopes:
  * If the nested scope is marked as taking a thin scope, it is changed as taking a thick scope. If it is marked as building a thin scope, it is marked as building a thick scope and the algorithm recurses into that scope. (Note that it cannot be marked as building a thick scope). The example below shows when this happens:

```js
function f() {
  var a = 1;
  function g() {
    // a is marked as lifted and f as building a thin scope.
    a += 1;
  }
  function h() {
    // a is marked as scoped and f as building a thick scope.
    with ({ b: 2 }) {
      a += 1;
    }
  }
}
```

If a scope changes from building a thin scope to building a thick scope, this invalidates all previously resolved variables. When this happens, the mode of all variables in that scope is changed to scoped.
