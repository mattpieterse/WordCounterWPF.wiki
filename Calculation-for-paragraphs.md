# Explanation

```cs
TextInterpreter.GetParagraphCount(string);
```

This method calculates the number of paragraphs present within a provided string. It achieves this by first standardizing newline characters across different operating systems and then iterating through the lines to identify paragraph breaks.

## Technical documentation

```cs
public static int GetParagraphCount(string text) {
    if (string.IsNullOrEmpty(text)) {
        return 0;
    }

    string converted = text
        .Replace("\r\n", "\n") // Convert: Carriage Return Line Feed (CRLF) -> Unix Line Feed (LF)
        .Replace("\r", "\n");  // Convert: Carriage Return (CR) -> Unix Line Feed (LF)

    int count = 0;
    var lines = converted.Trim().Split("\n", StringSplitOptions.RemoveEmptyEntries);

    foreach (string line in lines) {
        if (!string.IsNullOrEmpty(line)) {          // Check for consecutive empty newlines
            if (!string.IsNullOrWhiteSpace(line)) { // Check for lines with only whitespace
                count++;                            // Increment counter
            }
        }
    }

    return count;
}
```

### Logical Flow

- The method validates whether the parameter string is null or empty using `string.IsNullOrEmpty()` and invokes an early return condition, returning zero if it is true.
- In order for the method functionality to work across different platforms and from multiple sources, the newline character string must first be standardized before the string can be parsed. All occurrences of the Windows Carriage Return Line Feed (CRLF) and the MacOS-Classic Carriage Return (CR), are replaced with the Line Feed (LF) newline character used in Unix-based systems. This is done using the string `Replace()` method.

```cs
string converted = text
    .Replace("\r\n", "\n") // Convert: Carriage Return Line Feed (CRLF) -> Unix Line Feed (LF)
    .Replace("\r", "\n");  // Convert: Carriage Return (CR) -> Unix Line Feed (LF)
```

- 
