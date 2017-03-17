<h3>vi editor search text</h3>

<h4>:[range]s[ubstitute]/{old_text}/{new_text}/[flags] [count]</h4>

<h4>:%s/Calibri/SansSerif/g</h4>

<h4>Following are three possible flags.</h4>

<h4>[c]</h4> Confirm each substitution.
<h4>[g]</h4> Replace all occurrences in the line.
<h4>[i]</h4> Ignore case for the pattern.

<strong>Example 1 :</strong>. Substitute all occurrences of a text with another text in the whole file
<strong>:%s/old-text/new-text/g</strong>
<strong>%s</strong> – specifies all lines. Specifying the range as ‘%’ means do substitution in the entire file.


<strong>Example 2.</strong> Substitution of a text with another text within a single line
<strong>:s/I/We/gi</strong>


<strong>Example 3.</strong> Substitution of a text with another text within a range of lines
<strong>:1,10s/helo/hello/g</strong>

