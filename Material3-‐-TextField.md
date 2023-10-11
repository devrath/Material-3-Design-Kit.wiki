
<div align="center">

| **`Contents`** |
| -------- |
| [Demo representation](https://github.com/devrath/Material-3-Design-Kit/wiki/Material3-%E2%80%90-TextField#demo-representation) |
| [TextField](https://github.com/devrath/Material-3-Design-Kit/wiki/Material3-%E2%80%90-TextField#textfield---normal-one) |
| [OutlinedTextField](https://github.com/devrath/Material-3-Design-Kit/wiki/Material3-%E2%80%90-TextField#outlinedtextfield---that-has-borders) |

</div>

## `Demo representation`

<div align="center">

| **`Light Theme`** | **`Dark Theme`** |
| ---------------- | ------------------ |
| <img src="https://github.com/devrath/Material-3-Design-Kit/blob/main/Assets/TextField/light_theme_txt_field.png" width="190" height="360"/> | <img src="https://github.com/devrath/Material-3-Design-Kit/blob/main/Assets/TextField/dark_theme_txt_field.png" width="190" height="360"/> |

</div>


## `TextField` - Normal one
```kotlin
TextField(
                // Setting current value - Which is displayed
                value = valueState,
                // Updating new value to the displayed text
                onValueChange = { updatedText ->
                    if(updatedText.isDigitsOnly()){
                        // Set only if they are digits
                        valueState = updatedText
                    }
                },
                // Always use copy to modify a particular attribute
                textStyle = LocalTextStyle.current.copy(
                    textAlign = TextAlign.Left
                ),
                label = {
                    Text(text = "Enter your height")
                },
                placeholder = {
                    Text(text = "Height")
                },
                leadingIcon = {
                    Icon(
                        imageVector = Icons.Filled.Height,
                        contentDescription = "Person Height"
                    )
                },
                // It is the text that appears before the TEXT that user enters
                suffix = {
                    Text(text = "FEET")
                },
                // Number only
                keyboardOptions = KeyboardOptions(
                    keyboardType = KeyboardType.Number
                ),
                supportingText = {
                    Text(text = "Required Field")
                },
                isError = true
            )
        }
```

## `OutlinedTextField` - That has borders
```kotlin
OutlinedTextField(
            // Setting current value - Which is displayed
            value = valueStateTwo,
            // Updating new value to the displayed text
            onValueChange = { updatedText ->
                if(updatedText.isDigitsOnly()){
                    // Set only if they are digits
                    valueStateTwo = updatedText
                }
            },
            // Always use copy to modify a particular attribute
            textStyle = LocalTextStyle.current.copy(
                textAlign = TextAlign.Left
            ),
            label = {
                Text(text = "Enter your height")
            },
            placeholder = {
                Text(text = "Height")
            },
            leadingIcon = {
                Icon(
                    imageVector = Icons.Filled.Height,
                    contentDescription = "Person Height"
                )
            },
            // It is the text that appears before the TEXT that user enters
            suffix = {
                Text(text = "FEET")
            },
            // Number only
            keyboardOptions = KeyboardOptions(
                keyboardType = KeyboardType.Number
            ),
            supportingText = {
                Text(text = "Required Field")
            },
        )
    }
```