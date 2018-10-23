* Update on `props` change or local `state` changes.
  * Update includes following life cycle functions (only pre React 16)
    1. `componentWillReceiveProps()`
    1. `shouldComponentUpdate()`
    1. `componentWillUpdate()`
    1. `render()`
    1. `componentDidUpdate()`
* `render()` will always be called on an update but DOM is only replaced if React knows the DOM element is different
* Using arrow functions and `bind` in `render()` will cause DOM replacement during re-render because the arrow function is reallocated each `render()` invocation.
  * tl;dr no arrow functions or binds in `render()`
* In addition, creating HOCs (higher level components) in `render()` will cause React reconciliation to see the different component signatures and re-render the HOC with all its children.
* String interpolation: `` `some string text ${the_variable} some more text` ``
