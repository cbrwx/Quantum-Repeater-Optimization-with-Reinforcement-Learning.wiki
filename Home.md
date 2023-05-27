# Quantum Repeater Environment using Qiskit and Gym

The Quantum Repeater Environment is a code implementation that simulates the functionality of a quantum repeater. With the help of Gym and Qiskit libraries, the code is designed to model the behaviors of quantum communication over long distances, with error correction, entanglement purification, and modeling the channel conditions.

This Wiki contains a detailed step-by-step explanation of all the functions and classes implemented in the code as well as their purpose and usage.

Contents:
1. [QuantumRepeaterEnv class](#quantumrepeaterenv)
2. [Error Correction Circuits](#error-correction)
3. [Bell Pair Creation, Teleportation, and Swapping](#bell-pair-creation-teleportation-swapping)
4. [Entanglement Purification](#entanglement-purification)
5. [Quantum Memory](#quantum-memory) 
6. [Synchronization](#synchronization)
7. [Multiplexing](#multiplexing)
8. [Code Execution](#code-execution)
    
## QuantumRepeaterEnv class <a name="quantumrepeaterenv"></a>

The QuantumRepeaterEnv class is inherited from the Gym environment. It initializes the quantum circuit with Qiskit as well as an action space and an observation space using Gym. The class also contains several methods for implementing the main functionalities of the quantum repeater along with error handling and validations.

### Constructors and Validators

- __init__(self, paths): Initializes the environment, sets up the action space, observation space, and initializes the quantum circuit. It also checks if the input paths are valid by calling the valid_graph() method.
- valid_graph(paths): Checks the validity of the input paths. It returns True if all the paths are valid and have appropriate weights.

### Environment methods

- step(self, action): Takes a single step in the environment. If the action is 0, it applies error correction, and if the action is 1, it applies entanglement purification. This method also returns the observation, reward, and the done flag.
- reset(self): Resets the environment by reinitializing the quantum circuit and resetting the quantum channel.

### Quantum circuit methods

- initialize_quantum_circuit(): Initializes and returns a new quantum circuit.
- apply_error_correction(): Applies error correction to the quantum circuit.
- apply_entanglement_purification(): Applies entanglement purification to the quantum circuit.

### Channel measurement methods

- measure_channel_conditions(): Measures the channel conditions and returns a NumPy array representing the channel conditions.
- measure_transmission_fidelity(): Measures the transmission fidelity of the quantum circuit and returns its value.

### Auxiliary methods

- reset_quantum_channel(): Resets all the qubits and classical registers in the quantum circuit.
- dijkstra_shortest_path(self, source, destination): Finds and returns the shortest path between the source and destination vertices in the graph using Dijkstra's algorithm.

## Error Correction Circuits <a name="error-correction"></a>

- error_correction_circuit(num_repeater_stations): Creates and returns a list of error correction quantum circuits, one for each repeater station.
- error_correction(qc, a, crs): Applies an error correction technique within the quantum circuit and returns the error-corrected register.

## Bell Pair Creation, Teleportation, and Swapping <a name="bell-pair-creation-teleportation-swapping"></a>

- create_Bell_pair(qc, a, b): Creates a Bell pair between qubit 'a' and qubit 'b' in the quantum circuit.
- Bell_pair_teleportation(qc, frodo, gandalf, iluvatar, crz, crx): Implements the Bell pair teleportation protocol within the quantum circuit.
- entanglement_swapping(qc, a, b, crz, crx): Implements entanglement swapping in the quantum circuit.

## Entanglement Purification <a name="entanglement-purification"></a>

- entanglement_purification(qc, a, b, cr_same): Applies entanglement purification on the given qubit pair 'a' and 'b' in the quantum circuit.

## Quantum Memory <a name="quantum-memory"></a>

- quantum_memory(qc, a, duration): Applies quantum memory to a qubit 'a' in the quantum circuit for a specified duration.

## Synchronization <a name="synchronization"></a>

- synchronization(qc, ops, relative_clock): Synchronizes the quantum circuit with the given operations and relative clock.

## Multiplexing <a name="multiplexing"></a>

- multiplexing(qc, channels, names=None): Implements multiplexing in the quantum circuit by creating Bell pairs between the channels.

## Code Execution <a name="code-execution"></a>

1. Set up the environment and model.
2. Train the model using a PPO algorithm.
3. Evaluate the best model and load the best trained model.
4. Run a single episode using the best model.
5. Execute the repeater stations' error_correction_circuit(num_repeater_stations).
6. Calculate and print the shortest path between the source and destination.
7. Create Bell pairs, apply entanglement purification, and error correction on the quantum circuit.

For a more in-depth understanding of the code and its implementation details, please refer back to the provided code.
