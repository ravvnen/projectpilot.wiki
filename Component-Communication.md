Some of the fundamental philosophies that i built this VERY simple WeatherDashboard around was:

To clarify, we are dealing with 3 components: 
1. Parent component: ```WeatherPage```
2. Child component: ```WeatherDashboard```
3. Prop: ```WeatherDashboardProps```

1. **Lifting State Up** - The practice of moving state to a common parent component so that multiple components can share and manipulate the same data.

The parent component controls the state management, and in my case, it maintains ```isCelsius```, defines the toggle function for altering it, ```toggleTemperatureUnit```.

The child component is only rendering, or purely presentational. It receives the ```isCelsius``` state through props, and from this variable, determines if it should render Celsius or Fahrenheit. But fundamentally, it doesnt handle any state related changes. This brings me to the next point

2. **Unidirectional Data Flow** - Data flows down from parent to child via props, while events/actions flow up from child to parent via callback functions. In our example, we have the parent passing down the ```toggleTemperatureUnit``` to the child component as a prop, ``onToggleTemperatureUnit```. This is the function that the child calls when the button is clicked, whereafter the function is executed in the context of the parent component, where it has access to the parent's state. So the only thing that is "flowing up", is the the invocation or triggering of that function by the child. So in a clean sentence: ***The parent provides function references via props, and the child invokes these functions, which then execute in the parent's context**


3. **Prop Drilling** - Passing props through intermediate components to reach deeper components in the tree (though we're only seeing one level of this here).

4. **Controlled Components** - The parent component "controls" the child component's behavior by providing both data and the handlers to modify that data, further solidifying #2 

