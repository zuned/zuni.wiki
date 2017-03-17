### vi editor search text

***

**:[range]s[ubstitute]/{old_text}/{new_text}/[flags] [count]**

**:%s/Calibri/SansSerif/g**

Following are three possible flags.

* **[c]** Confirm each substitution.
* **[g]** Replace all occurrences in the line.
* **[i]** Ignore case for the pattern.

**Example 1**. Substitute all occurrences of a text with another text in the whole file

**:%s/old-text/new-text/g**

**%s** – specifies all lines. Specifying the range as ‘%’ means do substitution in the entire file.


**Example 2**. Substitution of a text with another text within a single line

**:s/I/We/gi**


**Example 3**. Substitution of a text with another text within a range of lines

**:1,10s/helo/hello/g**

