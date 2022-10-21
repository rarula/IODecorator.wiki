NBTが指定された条件に合致するかどうかを検証します

### 呼び出し
```mcfunction
function iodeco:api/validate
```

### 引数
| ストレージ | 型 | 説明 |
| :- | :- | :- |
| iodeco: in.name | string | 対象のNBTの名前 |
| iodeco: in.value | any | 対象のNBT |
| iodeco: in.{type} | Predicate | 指定する条件 (条件を設定せずとも、何らかのデータが設定されている場合は、型の制限が有効になります) |

### 戻り値
| ストレージ | 型 | 説明 |
| :- | :- | :- |
| iodeco: out.success | boolean | 検証の成否 (条件に合致した場合は `true`、それ以外の場合は `false`) |
| iodeco: out.error | [Error](https://github.com/rarula/IODecorator/wiki/Types#error) | 検証前に発生したエラー |
| iodeco: out.{type} | Result | 検証した結果 |

### 例
```mcfunction
#> example:util

data modify storage iodeco: in.value set from storage _ input

data modify storage iodeco: in.name set value "input"
data modify storage iodeco: in.string set value true
function iodeco:api/validate

data modify storage iodeco: in.errorList append from storage iodeco: out.error
data modify storage iodeco: in.errorList append from storage iodeco: out.string.error
function iodeco:api/throw

# ...
```
```mcfunction
data modify storage _ input set value 3
function example:util
# -> TypeMismatchError: Expected type of 'input' is 'string', but received type is 'int'.

data modify storage _ input set value "abc"
function example:util
# -> OK
```
