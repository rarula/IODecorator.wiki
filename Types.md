## Type
```
string Type = "byte" | "short" | "int" | "long" | "float" | "double" | "byte_array" | "string" | "list" | "compound" | "int_array" | "long_array"
```

## Error
```
compound Error = {
    name: string,
    message: TextComponent,
    nbtName: string,
    detail?: any
}
```

## Result
```
compound Result = {
    success: boolean,
    error: Error
}
```
