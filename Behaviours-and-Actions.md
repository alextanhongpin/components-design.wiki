### Behaviours and Actions

**Actions** are pure functions that are tied to views. They have the minimum information that the **Handlers** require in order to produce a **Behaviour**.

**Handlers** receives information from the **Actions** and decides what to carry out. They do not have information for neither the view or the models but can produce the next state. Handlers do not have any information about the Models, they just pass in the next state.

**Behaviours** are the result of the actions that has been handled. It will usually return a new application state (immutable) and optionally display the changes on the View. They can be `Observers` listening to the change in Models so that the View can be updated whenever the Models changed.

Actions and Handlers made up the Controllers in a typical MVC architecture. They contain business logics that will trigger a change in the models(states) and elicit behaviours.

+ Component exposes Actions
+ When user trigger an Action, it will be processed by the Handlers
+ When the Handler produces a successful output, component will elicit Behaviours
+ Example of Actions are `Click`, `Mousedown`, `Hover`, `Drag` etc.
+ Components should only dispatch the Actions, not triggering the Behaviours directly
+ Handlers are usually state machines that are responsible to produce the desired output.
+ Service calls are included in the Handlers.

E.g. OnClickButton

```javascript
/*
 * Actions
**/
function onClick(tagName) {
    const el = document.querySelector(tagName);
    return new Promise((resolve, reject) => {
        el.addEventListener('click', (evt) => {
            resolve(evt);
        }, false);
    });
}

/*
 * Handlers
**/
function logHandler(params) {
    console.log(params);
}

onClick('button').then(logHandler)



```