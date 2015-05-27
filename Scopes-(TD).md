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

