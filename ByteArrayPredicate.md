- [List of Validators](#list-of-validators)
  - [length](#length)
  - [minLength](#minlength)
  - [maxLength](#maxlength)
  - [equal](#equal)
  - [empty](#empty)
  - [includes](#includes)
  - [includesAny](#includesany)
  - [oneOf](#oneof)
  - [not](#not)

# List of Validators

## length
Test a byte array to have a specific length.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.byteArray.length | int | The length of the array |

## minLength
Test a byte array to have a minimum length.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.byteArray.minLength | int | The minimum length of the array |

## maxLength
Test a byte array to have a maximum length.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.byteArray.maxLength | int | The maximum length of the array |

## equal
Test a byte array to be equal to a specified byte array.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.byteArray.equal | byte_array | Expected value to match |

## empty
Test a byte array to be empty.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.byteArray.empty | true | - |

## includes
Tests if the byte array contains all the specified elements.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.byteArray.includes | byte[] | The elements to be included in the array |

## includesAny
Tests if the byte array contains any of the specified elements.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.byteArray.includesAny | byte[] | The elements to be included in the array |

## oneOf
Tests if the byte array is an element of the specified list.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.byteArray.oneOf | byte_array[] | List of possible values |

## not
Invert the following validators.

| Storage | Type | Description |
| :-      | :-   | :-          |
| iodeco: in.byteArray.not | ByteArrayPredicate | - |
