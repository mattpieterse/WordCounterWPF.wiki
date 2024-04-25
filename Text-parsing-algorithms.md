## Paragraphs

```cs
TextInterpreter.GetParagraphCount(string);
```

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

### Technical documentation

This method calculates the number of paragraphs present within a provided string. It achieves this by first standardizing newline characters across different operating systems and then iterating through the lines to identify paragraph breaks.

#### In-depth analysis

- The method validates whether the parameter string is null or empty using `string.IsNullOrEmpty()` and invokes an early return condition, returning zero if it is true.
- In order for the method functionality to work across different platforms and from multiple sources, the newline-character string must first be standardized before the string can be parsed. All occurrences of the Windows Carriage Return Line Feed (CRLF) and the MacOS-Classic Carriage Return (CR), are replaced with the Line Feed (LF) newline-character used in Unix-based systems. This is done using the string `Replace()` method.

```cs
string converted = text
    .Replace("\r\n", "\n") // Convert: Carriage Return Line Feed (CRLF) -> Unix Line Feed (LF)
    .Replace("\r", "\n");  // Convert: Carriage Return (CR) -> Unix Line Feed (LF)
```

- The converted string is then split into a string array, using the standardized Line Feed (LF) newline-character to separate the paragraphs within the string. Each paragraph must pass two conditions to eliminate any instances of edge cases that may return inaccurate results. If both conditions are met, the paragraph counter variable is incremented.
  - If a paragraph in the string array is null or empty, the algorithm detects it as being multiple newlines between a paragraph and continues to the next loop iteration. 
  - If a paragraph in the string array is null or contains only whitespace characters, the algorithm disregards it as a valid paragraph, as it does not contain any language symbols or digits, and continues to the next loop iteration. This validation primarily disregards paragraphs that only contain spaces and/or tabs.
- Once all paragraphs in the string array have been validated, the method will return the `count` value which represents the number of valid paragraphs found within the parameter string.

#### Known Issues

- The algorithm does not account for all potential newline characters, only the two specified.
- The algorithm is bound by the maximum length of a string.

_Last updated: 2024-04-25_
