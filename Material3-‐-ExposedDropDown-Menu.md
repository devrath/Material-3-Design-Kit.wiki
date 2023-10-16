<div align="center">

| **`Contents`** |
| -------- |
| [Demo representation](https://github.com/devrath/Material-3-Design-Kit/wiki/Material3-%E2%80%90-ExposedDropDown-Menu#demo-representation) |
| [Code](https://github.com/devrath/Material-3-Design-Kit/wiki/Material3-%E2%80%90-ExposedDropDown-Menu#code) |

</div>

## `Demo representation`

<div align="center">

| **`Light Theme`** | **`Dark Theme`** |
| ---------------- | ------------------ |
| <img src="https://github.com/devrath/Material-3-Design-Kit/blob/main/Assets/ExposedDropDown/drop_down_light_theme.gif" width="190" height="360"/> | <img src="https://github.com/devrath/Material-3-Design-Kit/blob/main/Assets/ExposedDropDown/drop_down_dark_theme.gif" width="190" height="360"/> |

</div>


## `Code`
```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun ScreenContent(modifier: Modifier = Modifier) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(30.dp),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally,
    ) {

        var isExpanded by remember { mutableStateOf(false) }

        var actionText by remember { mutableStateOf("") }

        ExposedDropdownMenuBox(
            expanded = isExpanded,
            onExpandedChange = {
                isExpanded = it
            }
        ) {
            TextField(
                value = actionText,
                onValueChange = { },
                readOnly = true,
                trailingIcon = {
                    ExposedDropdownMenuDefaults.TrailingIcon(
                        expanded = isExpanded
                    )
                },
                colors = ExposedDropdownMenuDefaults.textFieldColors(),
                modifier = Modifier.menuAnchor(),
                placeholder = { Text(text = "Action") }
            )

            ExposedDropdownMenu(
                expanded = isExpanded,
                onDismissRequest = { isExpanded = false }
            ) {
                DropdownMenuItem(
                    text = { Text(text = "Action - 1") },
                    onClick = {
                        actionText = "Action - 1"
                        isExpanded = false
                    }
                )
                DropdownMenuItem(
                    text = { Text(text = "Action - 2") },
                    onClick = {
                        actionText = "Action - 2"
                        isExpanded = false
                    }
                )
                DropdownMenuItem(
                    text = { Text(text = "Action - 3") },
                    onClick = {
                        actionText = "Action - 3"
                        isExpanded = false
                    }
                )
                DropdownMenuItem(
                    text = { Text(text = "Action - 4") },
                    onClick = {
                        actionText = "Action - 4"
                        isExpanded = false
                    }
                )
                DropdownMenuItem(
                    text = { Text(text = "Action - 5") },
                    onClick = {
                        actionText = "Action - 5"
                        isExpanded = false
                    }
                )

            }
        }

    }
}
```