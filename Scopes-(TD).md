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

