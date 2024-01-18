# State Machines

State machines define the behaviour of a component. They can have diffent types of state variables that are used to store state and interact with the outside. Their state is initialized via the `configure` function and is updated whenever their `update` function is called.

To use a state machine, a state machine instance must first be created via: `simulation.createStateMachineInstance(stateMachine)`

## Terminology

### Life Cycle

* **Configure** The `configure` function is called to initialize the state machine. In the function the parameters of the state machine can be read and variables can be read from and written to. Input & Output vectors however, can only be resized via the `resize` method.

* **Update** the `update` function is called to update the state of the state machine. Like in the `configure` function, the values of parameters can be read and the variables can be read from and written to. In contrast to the `configure` function, the state of inputs can be read and the status of outputs can be set here.

### State Variables

* **Input Vectors** allow the state machine to read data from connected networks. They are read-only variables that can be used inside the `update` function. Each entry of the input vector is its own variable, the size of the vector is configureable via the `resize` method in the `configure` function.

* **Output Vectors** allow the state machine to write data to connected networks. They are write-only variables that can be used inside the `update` function. Analogous to input vectors, output vectors also have a size which can be configured using the `resize` method in the `configure` function.

* **Variables** can be read from and written to by the state machine. They allow the state machine to store persistent data over simulation steps. Another use case is the allow for data exchange between the component and the state machine that is not related to connected networks (For example a component with a button, where the button can be used to controll the behaviour of the state machine).

* **Parameters** allow the configuration of the behaviour of the state machine. They can only be modified from outside the component and each modification will cause the component to reset and the `configure` function to be called. Parameters can have predicates to allow controll over which values are "valid" for a given parameter.

## Creating state machines

There are two supported ways to define a state machine.

### Builder based state machines

```kotlin
    val stateMachine = StateMachine.create(Identifier("namespace", "not")) {
        val input = declareInput("input") // Declare the input "input".
        val output = declareOutput("output") // Declare the output "output".

        update = { context ->
            // Set the output to the negated input.
            context[output] = !context[input].booleanState()
        }
    }
```

### Annotation based state machines

```kotlin
@StateMachineMeta("namespace", "not")
class Not : StateMachineTemplate {

    // Declare the input "input".
    @Input("input")
    lateinit var input: LogicState

    // Declare the output "output".
    @Output("output")
    lateinit var output: LogicState

    override fun update() {
        // Set the output to the negated input.
        output = !input.booleanState()
    }
}

// Generate the state machine from the class.
val stateMachine = StateMachine.generate<Not>()
```