To make sure that you can construct your commands properly, use the command constructor of the BananenBase. You can just extend your own command classes on this class.

The constructor is on: `BananenBase.command`.

# Constructor
First, the constructor. In your own constructor, call `super`, to construct from the command constructor.

## BananenBase
The first argument is the BananenBase object, that you get as the only parameter from your command constructor.

## Basic options
Next, the basic options. This is an object with three possible values.
| Name        | Required | Default | Value type | Description                    |
|-------------|----------|---------|------------|--------------------------------|
| Name        | Yes      | X       | String     | The name of the command        |
| Description | No       |         | String     | The description of the command |
| Enabled     | No       | True    | Boolean    | If the command is enabled.     |

## Module options
_Soon_