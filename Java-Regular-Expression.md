<strong>What Are Regular Expressions?</strong><br/>
<p><em>Regular expressions</em> are a way to describe a set of strings based on common characteristics shared by each string in the set. They can be used to search, edit, or manipulate text and data.</p>
<strong>Metacharacters</strong>
<p>Different types of metacharachters are:<strong> <([{\^-=$!|]})?*+.> </strong></p>
<p>There are two ways to force a metacharacter to be treated as an ordinary character:
	<ul>
		<li>precede the metacharacter with a backslash</li>
		<li>or enclose it within \Q (which starts the quote) and \E (which ends it).</li>
	</ul>
</p>
<table border="1" summary="regular expression constructs for the character classes">
<tbody><tr>
<th id="h1">Construct</th>
<th id="h2">Description</th>
</tr>
<tr>
<td headers="h1"><code>[abc]</code></td>
<td headers="h2">a, b, or c (simple class)</td>
</tr>
<tr>
<td headers="h1"><code>[^abc]</code></td>
<td headers="h2">Any character except a, b, or c (negation)</td>
</tr>
<tr>
<td headers="h1"><code>[a-zA-Z]</code></td>
<td headers="h2">a through z, or A through Z, inclusive (range)</td>
</tr>
<tr>
<td headers="h1"><code>[a-d[m-p]]</code></td>
<td headers="h2">a through d, or m through p: [a-dm-p] (union)</td>
</tr>
<tr>
<td headers="h1"><code>[a-z&amp;&amp;[def]]</code></td>
<td headers="h2">d, e, or f (intersection)</td>
</tr>
<tr>
<td headers="h1"><code>[a-z&amp;&amp;[^bc]]</code></td>
<td headers="h2">a through z, except for b and c: [ad-z] (subtraction)</td>
</tr>
<tr>
<td headers="h1"><code>[a-z&amp;&amp;[^m-p]]</code></td>
<td headers="h2">a through z, and not m through p: [a-lq-z] (subtraction)</td>
</tr>
</tbody></table>
<p>
<table>
	<tr><th>Regular Expression</th><th>Description</th></tr>
	<tr><td>[bcr]at</td><td>3 Character String that start with b or c or r and ends  with at</td></tr>
	<tr><td>[^bcr]at</td><td>3 Character String that does not start with b or c or r and ends  with at</td></tr>
	<tr><td>[0-4[6-8]]</td><td>It represent as Union of two set. Describe as Single Character String that can have value 0,1,2,3,4,6,7,8 </td></tr>
	<tr><td>[0-9&&[345]]</td><td>It represent as Intersection of two set. Describe as Single Character String that can have value 3,4,5 </td></tr>
	<tr><td>[2-8&&[4-6]]</td><td>It represent as Intersection of two set. Describe as Single Character String that can have value 4,5,6 </td></tr>
	<tr><td>[0-9&&[^345]]</td><td>It represent as Subtraction of two set. Describe as Single Character String that can have any value between 0 to 9 except 3,4,5</td></tr>
</table>
</p>

<strong>Predefined Character Classes</strong>
<p>The Pattern API contains a number of useful predefined character classes, which offer convenient shorthands for commonly used regular expressions</p>

<table border="1" summary="Predefined character classes">
<tbody><tr>
<th id="h1">Construct</th>
<th id="h2">Description</th>
</tr>
<tr>
<td headers="h1"><code>.</code></td>
<td headers="h2">Any character (may or may not match line terminators)</td>
</tr>
<tr>
<td headers="h1"><code>\d</code></td>
<td headers="h2">A digit: <code>[0-9]</code></td>
</tr>
<tr>
<td headers="h1"><code>\D</code></td>
<td headers="h2">A non-digit: <code>[^0-9]</code></td>
</tr>
<tr>
<td headers="h1"><code>\s</code></td>
<td headers="h2">A whitespace character: <code>[ \t\n\x0B\f\r]</code></td>
</tr>
<tr>
<td headers="h1"><code>\S</code></td>
<td headers="h2">A non-whitespace character: <code>[^\s]</code></td>
</tr>
<tr>
<td headers="h1"><code>\w</code></td>
<td headers="h2">A word character: <code>[a-zA-Z_0-9]</code></td>
</tr>
<tr>
<td headers="h1"><code>\W</code></td>
<td headers="h2">A non-word character: <code>[^\w]</code></td>
</tr>
</tbody></table>

<strong>How to use construct with esacape character?</strong>
<p>Constructs beginning with a backslash are called escaped constructs. For usage:
<pre>private final String REGEX = "\\d"; // a single digit</pre>

<strong>Quantifiers</strong>
<p><strong>Differences Among Greedy, Reluctant, and Possessive Quantifiers: </strong>
<ul>
 <li><strong>Greedy quantifiers</strong> are considered "greedy" because they force the matcher to read in, or eat, the entire input string prior to attempting the first match. If the first match attempt (the entire input string) fails, the matcher backs off the input string by one character and tries again, repeating the process until a match is found or there are no more characters left to back off from. Depending on the quantifier used in the expression, the last thing it will try matching against is 1 or 0 characters.</li>
 <li>The <strong>reluctant quantifiers</strong>, however, take the opposite approach: They start at the beginning of the input string, then reluctantly eat one character at a time looking for a match. The last thing they try is the entire input string.</li>
 <li>Finally, the <strong>possessive quantifiers</strong> always eat the entire input string, trying once (and only once) for a match. Unlike the greedy quantifiers, possessive quantifiers never back off, even if doing so would allow the overall match to succeed.</li>
</ul>
</p>
<p>To illustrate, consider the input string xfooxxxxxxfoo.</p>
<pre> 
Enter your regex: .*foo  // greedy quantifier
Enter input string to search: xfooxxxxxxfoo
I found the text "xfooxxxxxxfoo" starting at index 0 and ending at index 13.

Enter your regex: .*?foo  // reluctant quantifier
Enter input string to search: xfooxxxxxxfoo
I found the text "xfoo" starting at index 0 and ending at index 4.
I found the text "xxxxxxfoo" starting at index 4 and ending at index 13.

Enter your regex: .*+foo // possessive quantifier
Enter input string to search: xfooxxxxxxfoo
No match found.
</pre>
<p>The first example uses the greedy quantifier .* to find "anything", zero or more times, followed by the letters "f" "o" "o". Because the quantifier is greedy, the .* portion of the expression first eats the entire input string. At this point, the overall expression cannot succeed, because the last three letters ("f" "o" "o") have already been consumed. So the matcher slowly backs off one letter at a time until the rightmost occurrence of "foo" has been regurgitated, at which point the match succeeds and the search ends.</p>
<p>The second example, however, is reluctant, so it starts by first consuming "nothing". Because "foo" doesn't appear at the beginning of the string, it's forced to swallow the first letter (an "x"), which triggers the first match at 0 and 4. Our test harness continues the process until the input string is exhausted. It finds another match at 4 and 13.</p>
<p>The third example fails to find a match because the quantifier is possessive. In this case, the entire input string is consumed by .*+, leaving nothing left over to satisfy the "foo" at the end of the expression. Use a possessive quantifier for situations where you want to seize all of something without ever backing off; it will outperform the equivalent greedy quantifier in cases where the match is not immediately found.</p>
<table border="1" cellspacing="2" cellpadding="0" summary="table of greedy, reluctant, and possessive quantifiers">
<tbody><tr>
<th id="h1">Greedy</th>
<th id="h2">Reluctant</th>
<th id="h3">Possessive</th>
<th id="h4">Meaning</th>
</tr>
<tr>
<td headers="h1"><code>X?</code></td>
<td headers="h2"><code>X??</code></td>
<td headers="h3"><code>X?+</code></td>
<td headers="h4"><code style="font-style: italic">X</code>, once or not at all</td>
</tr>
<tr>
<td headers="h1"><code>X*</code></td>
<td headers="h2"><code>X*?</code></td>
<td headers="h3"><code>X*+</code></td>
<td headers="h4"><code style="font-style: italic">X</code>, zero or more times</td>
</tr>
<tr>
<td headers="h1"><code>X+</code></td>
<td headers="h2"><code>X+?</code></td>
<td headers="h3"><code>X++</code></td>
<td headers="h4"><code style="font-style: italic">X</code>, one or more times</td>
</tr>
<tr>
<td headers="h1"><code>X{n}</code></td>
<td headers="h2"><code>X{n}?</code></td>
<td headers="h3"><code>X{n}+</code></td>
<td headers="h4"><code style="font-style: italic">X</code>, exactly <i><code>n</code></i> times</td>
</tr>
<tr>
<td headers="h1"><code>X{n,}</code></td>
<td headers="h2"><code>X{n,}?</code></td>
<td headers="h3"><code>X{n,}+</code></td>
<td headers="h4"><code style="font-style: italic">X</code>, at least <i><code>n</code></i> times</td>
</tr>
<tr>
<td headers="h1"><code>X{n,m}</code></td>
<td headers="h2"><code>X{n,m}?</code></td>
<td headers="h3"><code>X{n,m}+</code></td>
<td headers="h4"><code style="font-style: italic">X</code>, at least <i><code>n</code></i> but not more than <i><code>m</code></i> times</td>
</tr>
</tbody></table>
<strong>Capturing Groups</strong>
<p>Capturing groups are a way to treat multiple characters as a single unit</p>
<p>Capturing groups are a way to treat multiple characters as a single unit. They are created by placing the characters to be grouped inside a set of parentheses. For example, the regular expression (dog) creates a single group containing the letters "d" "o" and "g".</p>

<strong>Boundary Matchers</strong>
<table border="1" cellspacing="2" cellpadding="0" summary="a description of all boundary matchers">
<tbody><tr>
<th id="h1">Boundary Construct</th>
<th id="h2">Description</th>
</tr>
<tr>
<td headers="h1"><code>^</code></td>
<td headers="h2">The beginning of a line</td>
</tr>
<tr>
<td headers="h1"><code>$</code></td>
<td headers="h2">The end of a line</td>
</tr>
<tr>
<td headers="h1"><code>\b</code></td>
<td headers="h2">A word boundary</td>
</tr>
<tr>
<td headers="h1"><code>\B</code></td>
<td headers="h2">A non-word boundary</td>
</tr>
<tr>
<td headers="h1"><code>\A</code></td>
<td headers="h2">The beginning of the input</td>
</tr>
<tr>
<td headers="h1"><code>\G</code></td>
<td headers="h2">The end of the previous match</td>
</tr>
<tr>
<td headers="h1"><code>\Z</code></td>
<td headers="h2">The end of the input but for the final terminator, if any</td>
</tr>
<tr>
<td headers="h1"><code>\z</code></td>
<td headers="h2">The end of the input</td>
</tr>
</tbody></table>

<strong>How Are Regular Expressions Represented in java.util.regex Package?</strong>
<p>The java.util.regex package primarily consists of three classes: Pattern, Matcher, and PatternSyntaxException.
 <ul>
	<li>A <em>Pattern</em> object is a compiled representation of a regular expression. The <em>Pattern</em> class provides no public constructors. To create a <em>pattern</em>, we must first invoke one of its public static compile methods, which will then return a <em>Pattern</em> object. These methods accept a regular expression as the first argument;</li>
	<li>A <em>Matcher</em> object is the engine that interprets the pattern and performs match operations against an input string. Like the <em>Pattern</em> class, <em>Matcher</em> defines no public constructors. We obtain a <em>Matcher</em> by invoking the matcher method on a <em>Pattern</em> object</li>
	<li>A <em>PatternSyntaxException</em> object is an unchecked exception that indicates a syntax error in a regular expression pattern.</li>
 </ul>
</p>
<p>

</p>

<pre>
	public static void main(String[] args){
        Console console = System.console();
        if (console == null) {
            System.err.println("No console.");
            System.exit(1);
        }
        while (true) {

            Pattern pattern = 
            Pattern.compile(console.readLine("%nEnter your regex: "));

            Matcher matcher = 
            pattern.matcher(console.readLine("Enter input string to search: "));

            boolean found = false;
            while (matcher.find()) {
                console.format("I found the text" +
                    " \"%s\" starting at " +
                    "index %d and ending at index %d.%n",
                    matcher.group(),
                    matcher.start(),
                    matcher.end());
                found = true;
            }
            if(!found){
                console.format("No match found.%n");
            }
        }
    }
</pre>
<p>Let's see how to use Api </p>
<pre>Pattern pattern = Pattern.compile(console.readLine("%nEnter your regex: "));</pre>
<p>Here console.readLine() : will take input from console , where we provide regular expression String.<br/>To initialize console use java.io.Console console = System.console();</p>
<pre>Matcher matcher = pattern.matcher(console.readLine("Enter input string to search: "));</pre>
<p>Note pattern object is used to retrieve matcher object, pattern object will take input as String to match against regular expression.</p>	
<pre>matcher.find()</pre>


[Regular Expression Examples](http://www.mkyong.com/tutorials/java-regular-expression-tutorials/)
<br/>
[Another Good Tutorial](http://ocpsoft.org/opensource/guide-to-regular-expressions-in-java-part-1/)
<br/>
[Good Read](http://www.programminginterviews.info/2012/07/regular-expressions-interview.html)