# Explanation

Imagine you have a text box filled with text. This method helps you count how many separate paragraphs are in that text, even if there are blank lines or a single line at the end. It does this by checking each character in the text and keeping track of whether it's inside a paragraph or not.

- If it finds a bunch of letters or symbols that aren't spaces, it considers it the beginning of a new paragraph (unless it's the very last line). If it encounters a space, it might be the end of a paragraph, but only if there aren't more spaces or a newline character following it (like hitting <kbd>enter</kbd> twice).
- Finally, it checks if the last line has any content and counts it as a paragraph if it does.

## Technical documentation

The method takes a string text as input, representing the content to be analyzed. It returns an integer value indicating the number of paragraphs found.

```cs
public static int GetParagraphCount(string text) {
    if (string.IsNullOrEmpty(text)) {
        return 0;
    }

    int count = 0;
    bool isInsideParagraph = false;
    for (int i = 0; i < text.Length; i++) {
        char c = text[i];

        // Check for non-white character
        if (!char.IsWhiteSpace(c) && (i != text.Length - 1)) {
            // Check if still inside of a paragraph
            if (!isInsideParagraph) {
                isInsideParagraph = true;
                count++;
            }
        }
        else { // End of paragraph with consecutive empty lines
            isInsideParagraph = false;
        }
    }

    // Check if this is the final paragraph
    if (isInsideParagraph) {
        count++;
    }

    return count;
}
```

### Logical flow

This method effectively addresses edge cases like single-line content, consecutive empty lines, and content followed by a single newline, providing a more robust solution for counting paragraphs than by simply tracking the occurrence of newline characters.

1. It checks if the text is null or empty. If so, it returns 0 (no paragraphs).
2. **Tracking state:**
    1. `isInsideParagraph (boolean):` A flag that indicates whether the code is currently processing characters within a paragraph (true) or not (false).
    2. `count (integer):` Keeps track of the total number of paragraphs identified.
3. It iterates through each character in the text string using a for loop with an index of i.
4. It checks if the current character is not whitespace and the index (i) is not pointing to the last character (text.Length - 1). This ensures the newline at the end isn't treated as a new paragraph.
    1. If both conditions are true, it considers it the beginning of a new paragraph and sets `isInsideParagraph` to true, incrementing the counter.
5.  If the current character is a newline (`\n`), it sets `inParagraph` to false only if it's not the last character. This way, a single line with content followed by a newline is counted as a single paragraph.
6. After iterating through all characters, it checks the final state of `isInsideParagraph`. If it's true, it means the last line has content and should be counted, so it increments the counter one last time.
7. Finally, the method returns the `count`, which represents the total number of paragraphs identified in the text.

