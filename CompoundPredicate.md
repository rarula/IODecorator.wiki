- [List of Validators](#list-of-validators)
  - [equal](#equal)
  - [empty](#empty)
  - [oneOf](#oneof)
  - [not](#not)

# List of Validators

## equal
Test a compound to be equal to a specified compound.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.compound.equal | compound | Expected value to match |

## empty
Test a compound to be empty.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.compound.empty | true | - |

## oneOf
Tests if the compound is an element of the specified list.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.compound.oneOf | compound[] | List of possible values |

## not
Invert the following validators.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.compound.not | CompoundPredicate | - |
