#Views

> Design should be simple, and that is why it is complicated.

Views from a different perspective:

+ For **users**, the View is a static/interactable component with known functionality. 
+ For **designers**, the View is a pretty thing on the screen.
+ For **developers**, the View is a dumb view that displays a model.

### So what is a View?

+ View can be `static` or `dynamic`.
+ Static View are also know as `containers` or `layouts`.
+ Static View are meant for display purpose, or holds layout information.
+ Static View can be responsive layouts, wrappers, header-footer-layout, main, aside, split view, list with image, card deck and holders.
+ Styling should be placed in container.
+ Container can hold children component.
+ Children View should fit to the parent container.
+ Standardize the visual design for consistency.
+ Color palette, typography, sizing, grids, positional elements should be standardized.
+ Components should be as dumb as possible.
+ Dumb components holds no business logic.
+ Conditionals should be not have more than two levels of nesting.
+ Use `Factory Pattern` or `State Machine` for handling conditionals.
+ Parse data before passing to the component.
+ Conditionals can be authorization, permissions, empty data checking.
+ Build atomic components, large components are build through composition.
+ Dynamic Views are interactable
+ Dynamic Views change based on the data that is passed in.
+ Dynamic Views handles empty states, normal state, paginated state, loading state, etc.
+ Separate Views based on lifecycles, and add the appropriate hooks to the lifecycles.
+ Communicate with the component lifecycles using Publish/Subscribe pattern.
+ Views have lifecycles - componentWillMount, componentDidMount, componentWillUnmount, componentWillReceiveProps, etc. 
+ Business logic should not be placed in the lifecycle.
+ Views can be added, removed, or updated from the parent.
+ View can be disabled, enabled, or muted (state), or made immutable.
+ View can handle empty Model
+ View should accept only the desired models
+ 

### CSS Tips

+ Use a standardized naming pattern like BEM (Block-Element-Modifier) or Atomic CSS to avoid conflicts in class names and to standardize naming pattern.
+ Place positional CSS in the static views, not the children component.
+ Avoid hardcoding width and height - children component should fit the parent container.
+ Avoid mixing the vertical and horizontal width.
+ When toggling component, avoid hiding/showing the component, directly unmount the component
+ Use classes for styling, use js-hooks when binding events to the view.
+ Define a standard metric for size or styling. E.g. fontSize h1-h6, color: c1-c6.

