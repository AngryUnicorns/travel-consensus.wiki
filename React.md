# ReactJS
This framework (well, library) manages View. It renders Components to html `<div>` elements to produce a web app.

## JSX / Virtual DOM
React uses Mithril-like syntax, which adds overhead in producing html: `React.createElement("div", null, "Hello World")`. So we program in simplified JSX syntax which will be compiled into JS: `<div>Hello World!</div>`.

React maintains a DOM. If any component changes, the data is considered _dirty_, and a virtual DOM system will immediately make an update patch in the actual DOM.

## Components
Each component has its own scope with `this.state` (local) variables, which are not accessible outside of the component. So in order for Child components to have shared information, they need a common Parent component.

A parent component may pass its State information on to children components using Props. The syntax to use in the parent to make a prop for a child is `<ChildName variableNameAccessibleInChild = {this.state.friends} />`. Then, whenever `this.props.variableNameAccessibleInChild` is accessed in the ChildName child, it will reflect the current state of the parent's `this.state.friends` variable.

Components are made with _React.createClass_ and rendered with _ReactDOM.render_. The getInitialState property sets up any default state variables of the component. There are several other built in properties that may be used in a component, most importantly _render_. What happens in render happens on the page.

### For example
In our code, the left sidebar ([GlobalSidebar.jsx](https://github.com/travel-consensus/travel-consensus/blob/master/client/components/GlobalSidebar.jsx)) is composed of two nested components, [TaskList.jsx](https://github.com/travel-consensus/travel-consensus/blob/master/client/components/TaskList.jsx) and [TaskItem.jsx](https://github.com/travel-consensus/travel-consensus/blob/master/client/components/TaskItem.jsx). GlobalSidebar.jsx references <TaskList /> (TaskList.jsx), and TaskList.jsx in turn makes use of <TaskItem /> (TaskItem.jsx).

## Events
React has event-listener methods including onClick, onSubmit, and onChange. An input box can update a state variable in real-time, and this state variable can be displayed in real time.

## References
* [Good tutorial to work through](http://tylermcginnis.com/reactjs-tutorial-a-comprehensive-guide-to-building-apps-with-react/)
* [Official Facebook documentation](https://facebook.github.io/react/docs/tutorial.html)
* [Egghead.io tutorial](https://egghead.io/lessons/react-state-basics)
* [Cheng: Refactoring React es5-es6](http://cheng.logdown.com/posts/2015/09/29/converting-es5-react-to-es6#comment-2525609803)
* [Kris Jordan: Refactoring React es5-es6](http://www.newmediacampaigns.com/blog/refactoring-react-components-to-es6-classes)