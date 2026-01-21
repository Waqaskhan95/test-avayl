# Rich Text Editor with Page Breaks

This project is a simple rich text editor built with HTML, CSS, and JavaScript. It allows users to edit text, insert tables, lists, and images, and most importantly, set page breaks based on a specified height to simulate pagination.

## Features

- **Text Formatting**: Bold, italic, underline.
- **Insert Elements**: Tables, bullet/number lists, images.
- **Page Breaks**: Dynamically split content into pages of a specified pixel height, with visual breaks (horizontal lines).
- **Remerging**: Changing the height re-processes the content, removing old breaks and applying new ones.
- **Content Splitting**: Handles text paragraphs by splitting at word boundaries; prepares for tables and lists; moves images/lists to next page if they exceed height.

## How to Use

1. Open `coding_task.html` in a web browser.
2. Use the toolbar to format text or insert elements.
3. Enter a height (in pixels) in the "Page Height" input (e.g., 1000).
4. Click "Set" to apply page breaks.
5. Content will be split into pages, with `<hr>` lines as breaks.

## Code Explanation

The core functionality is in the `setPageBreak()` function in the `<script>` tag.

### Pseudo Code for `setPageBreak()`

```
function setPageBreak():
    // Get the page height from input and validate
    pageHeight = parse integer from 'pageHeight' input
    if pageHeight is invalid or <= 0, exit

    // Remove all existing page breaks to allow remerging
    remove all elements with class 'page-break' from editor

    // Initialize cumulative height for current page
    cumulativeHeight = 0

    // Loop through each child element in the editor (snapshot to avoid live collection issues)
    for each child in snapshot of editor.children:
        // Measure the rendered height of the child element
        clone = deep clone of child
        tempDiv = create hidden div, append clone, get offsetHeight, remove tempDiv
        childHeight = measured height

        // Check if adding child exceeds current page height
        if cumulativeHeight + childHeight > pageHeight:
            // If child is text-only and taller than page, split it
            if childHeight > pageHeight and child has no children and has text:
                words = split child.textContent by spaces
                currentText = ''
                tempDiv2 = create hidden div for measuring
                for each word in words:
                    testText = currentText + space + word (if currentText not empty)
                    set tempDiv2.textContent to testText
                    measure height of tempDiv2
                    if cumulativeHeight + measured height > pageHeight:
                        if currentText not empty:
                            create newDiv with currentText
                            insert newDiv before child
                            create pageBreak div with <hr>
                            insert pageBreak before child
                            cumulativeHeight = 0
                        currentText = word
                    else:
                        currentText = testText
                remove tempDiv2
                set child.textContent to currentText
            else:
                // For other elements, insert page break before child
                create pageBreak div with <hr>
                insert pageBreak before child
                cumulativeHeight = childHeight
        else:
            // Child fits, add to cumulative
            cumulativeHeight += childHeight
```

### Thought Process for Other Elements

- **Tables**: To split, loop through table rows, accumulate rows in a temp table, measure cumulative height, insert break when exceeds, start new table on next page.
- **Lists**: Similar to tables, accumulate list items in temp list, measure, split when exceeds.
- **Images**: Can't split easily, so move whole image to next page by inserting break before it.
- **Real-Time Pagination**: Would require MutationObserver to detect edits and re-run pagination incrementally, but complex due to reflow—skipped for simplicity.

## Requirements

- Modern web browser with JavaScript enabled.
- No external dependencies.

