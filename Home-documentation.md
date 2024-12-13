# Neural Network Configuration Guide

## Overview
This guide explains how to configure neural networks using configuration files for the My_Torch project. The configuration system allows you to define custom neural network architectures without modifying the code.

## Configuration File Format

Create a text file with the following parameters:

```config
nb_inputs=<number>
nb_layers=<number>
learning_rate=<float>
nb_output_neurons=<number>
nb_neuron_layout_1=<neurons>, <activation_function>
nb_neuron_layout_2=<neurons>, <activation_function>
...
nb_neuron_layout_N=<neurons>, <activation_function>
```

### Parameters

- **nb_inputs**: Number of input neurons (integer)
- **nb_layers**: Total number of hidden layers (integer)
- **learning_rate**: Learning rate for training (float)
- **nb_output_neurons**: Number of output neurons (integer)
- **nb_neuron_layout_X**: Configuration for layer X, where:
  - `neurons`: Number of neurons in the layer
  - `activation_function`: Activation function for the layer

### Available Activation Functions

- `SIGMOID`: Sigmoid activation function (recommended for hidden layers)
- `HEAVYSIDE`: Step function (recommended for output layer)
- `RELU`: Rectified Linear Unit

## Example Configuration

```config
nb_inputs=67
nb_layers=5
learning_rate=1
nb_output_neurons=6
nb_neuron_layout_1=4, SIGMOID
nb_neuron_layout_2=5, SIGMOID
nb_neuron_layout_3=5, SIGMOID
nb_neuron_layout_4=5, SIGMOID
nb_neuron_layout_5=5, SIGMOID
```

## Usage

### Generating Networks

Use the generator binary to create neural networks from your configuration:

```bash
./my_torch_generator config_file_1 nb_1 [config_file_2 nb_2...]
```

Where:
- `config_file_X`: Path to your configuration file
- `nb_X`: Number of networks to generate with that configuration

Example:
```bash
./my_torch_generator my_network.conf 3
```

This will generate 3 neural networks using the configuration in `my_network.conf`:
- `my_network_1.nn`
- `my_network_2.nn`
- `my_network_3.nn`

### Network Structure

The generated networks will have:
1. Input layer with `nb_inputs` neurons
2. Hidden layers as specified by `nb_neuron_layout_X`
3. Output layer with `nb_output_neurons` neurons

## Best Practices

1. **Input Layer**: Match the number of inputs to your data (e.g., 67 for chess state analysis)
2. **Hidden Layers**: 
   - Start with 2-5 hidden layers
   - Use SIGMOID activation for better gradient flow
3. **Output Layer**:
   - Set to 6 neurons for chess state classification
   - Use HEAVYSIDE activation for classification tasks
4. **Learning Rate**:
   - Start with values between 0.1 and 1.0
   - Adjust based on training performance

## Limitations

1. Each layer must have its activation function specified
2. The number of layers must match `nb_layers`
3. Output layer size is fixed for specific tasks (e.g., 6 for chess state classification)

## Error Handling

The configuration parser will exit with code 84 if:
- Required parameters are missing
- Invalid activation functions are specified
- Layer count doesn't match `nb_layers`
- Invalid numeric values are provided

## File Naming Convention

Generated networks follow the pattern:
```
<config_filename>_<number>.nn
```

Where `<number>` starts from 1 and increments for each generated network.
```