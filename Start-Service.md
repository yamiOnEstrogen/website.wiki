# Start Service

The Start Service file is a script that checks the config file for errors and verifies if certain items in the config file need to be integers, strings, or booleans.

## Usage

To use the Start Service file, run the following command:

```bash
npm run start_service -- [help | verbose]
```


## Command Line Arguments

The Start Service file accepts one of the following command line arguments:

* -- help: Displays the help menu.
* -- verbose: Shows everything that is happening.

## Checking for Errors
The Start Service file checks the config file for errors. If any errors are found, an error message is displayed and the script stops running.

## Data Type Validation
The Start Service file also verifies if certain items in the config file need to be integers, strings, or booleans. If an item is not of the expected data type, an error message is displayed and the script stops running.

## Example Usage
```bash
npm run start_service -- verbose
```

This command will run the Start Service file in verbose mode, which will display everything that is happening during the script's execution.

```bash
npm run start_service -- help
```

This command will display the help menu for the Start Service file.


