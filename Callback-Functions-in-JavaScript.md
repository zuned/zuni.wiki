<p>If you’re fairly inexperienced with JavaScript but you’ve used jQuery, then its likely you’ve used <a href="http://en.wikipedia.org/wiki/Callback_(computer_programming)">callback functions</a>. But maybe you don’t fully understand how they work or how they’re implemented.</p>
<p>In this post, which is based on what I’ve learned about callback functions, I’ll try to enlighten you on this fairly common JavaScript technique. And maybe some of our JavaScript experts can chime in and let me know what I’ve omitted or oversimplified.</p>
<h2>What is a Callback Function?</h2>
<p>The above-linked Wikipedia article defines it nicely:</p>
<blockquote><p>A reference to executable code, or a piece of executable code, that is passed as an argument to other code.</p></blockquote>
<p>Here’s a simple example that’s probably quite familiar to everyone, taken from jQuery:</p>
<div class="dp-highlighter"><ol start="1" class="dp-c"><li class="alt"><span><span>$(</span><span class="string">'#element'</span><span>).fadeIn(</span><span class="string">'slow'</span><span>,&nbsp;</span><span class="keyword">function</span><span>()&nbsp;{&nbsp;&nbsp;</span></span></li><li class=""><span>&nbsp;&nbsp;&nbsp;&nbsp;<span class="comment">//&nbsp;callback&nbsp;function</span><span>&nbsp;&nbsp;</span></span></li><li class="alt"><span>});&nbsp;&nbsp;</span></li></ol></div><pre class="js" name="code" style="display: none;">$('#element').fadeIn('slow', function() {
    // callback function
});
</pre>
<p>This is a call to jQuery’s <a href="http://api.jquery.com/fadeIn/">fadeIn()</a> method. This method accepts two arguments: The speed of the fade-in and an optional callback function. In that function you can put whatever you want.</p>
<p>When the <code>fadeIn()</code> method is completed, then the callback function (if present) will be executed. So, depending on the speed chosen, there could be a noticeable delay before the callback function code is executed. You can read more about jQuery’s callback functions <a href="http://docs.jquery.com/How_jQuery_Works#Callback_and_Functions">here</a>.</p>
<h2>How to Write a Callback Function</h2>
<p>If you’re writing your own functions or methods, then you might come across a need for a callback function. Here’s a very simple example of a custom callback function:</p>
<div class="dp-highlighter"><ol start="1" class="dp-c"><li class="alt"><span><span class="keyword">function</span><span>&nbsp;mySandwich(param1,&nbsp;param2,&nbsp;callback)&nbsp;{&nbsp;&nbsp;</span></span></li><li class=""><span>&nbsp;&nbsp;&nbsp;&nbsp;alert(<span class="string">'Started&nbsp;eating&nbsp;my&nbsp;sandwich.\n\nIt&nbsp;has:&nbsp;'</span><span>&nbsp;+&nbsp;param1&nbsp;+&nbsp;</span><span class="string">',&nbsp;'</span><span>&nbsp;+&nbsp;param2);&nbsp;&nbsp;</span></span></li><li class="alt"><span>&nbsp;&nbsp;&nbsp;&nbsp;callback();&nbsp;&nbsp;</span></li><li class=""><span>}&nbsp;&nbsp;</span></li><li class="alt"><span>&nbsp;&nbsp;</span></li><li class=""><span>mySandwich(<span class="string">'ham'</span><span>,&nbsp;</span><span class="string">'cheese'</span><span>,&nbsp;</span><span class="keyword">function</span><span>()&nbsp;{&nbsp;&nbsp;</span></span></li><li class="alt"><span>&nbsp;&nbsp;&nbsp;&nbsp;alert(<span class="string">'Finished&nbsp;eating&nbsp;my&nbsp;sandwich.'</span><span>);&nbsp;&nbsp;</span></span></li><li class=""><span>});&nbsp;&nbsp;</span></li></ol></div><pre class="js" name="code" style="display: none;">function mySandwich(param1, param2, callback) {
    alert('Started eating my sandwich.\n\nIt has: ' + param1 + ', ' + param2);
    callback();
}

mySandwich('ham', 'cheese', function() {
    alert('Finished eating my sandwich.');
});
</pre>
<p>Here we have a function called <code>mySandwich</code> and it accepts three parameters. The third parameter is the callback function. When the function executes, it spits out an alert message with the passed values displayed. Then it executes the callback function.</p>
<p>Notice that the actual parameter is just “callback” (without parentheses), but then when the callback is executed, it’s done using parentheses. You can call this parameter whatever you want, I just used “callback” so it’s obvious what’s going on.</p>
<p>The callback function itself is defined in the third argument passed to the function call. That code has another alert message to tell you that the callback code has now executed. You can see in this simple example that an argument passed into a function can be a function itself, and this is what makes callbacks possible in JavaScript.</p>
<p>Here’s <a href="http://jsbin.com/ozuloq/edit#preview">a JSBin</a> that uses the simple example above.</p>
<h2>Make the Callback Optional</h2>
<p>One thing you’ll notice about jQuery callbacks is that they’re optional. This means if a method accepts a callback, it won’t return an error if a callback is not included. In our simple example, the page will return an error if we call the function without a callback, like this:</p>
<div class="dp-highlighter"><ol start="1" class="dp-c"><li class="alt"><span><span class="keyword">function</span><span>&nbsp;mySandwich(param1,&nbsp;param2,&nbsp;callback)&nbsp;{&nbsp;&nbsp;</span></span></li><li class=""><span>&nbsp;&nbsp;&nbsp;&nbsp;alert(<span class="string">'Started&nbsp;eating&nbsp;my&nbsp;sandwich.\n\nIt&nbsp;has:&nbsp;'</span><span>&nbsp;+&nbsp;param1&nbsp;+&nbsp;</span><span class="string">',&nbsp;'</span><span>&nbsp;+&nbsp;param2);&nbsp;&nbsp;</span></span></li><li class="alt"><span>&nbsp;&nbsp;&nbsp;&nbsp;callback();&nbsp;&nbsp;</span></li><li class=""><span>}&nbsp;&nbsp;</span></li><li class="alt"><span>&nbsp;&nbsp;</span></li><li class=""><span>mySandwich(<span class="string">'ham'</span><span>,&nbsp;</span><span class="string">'cheese'</span><span>);&nbsp;&nbsp;</span></span></li></ol></div><pre class="js" name="code" style="display: none;">function mySandwich(param1, param2, callback) {
    alert('Started eating my sandwich.\n\nIt has: ' + param1 + ', ' + param2);
    callback();
}

mySandwich('ham', 'cheese');
</pre>
<p>You can see this in action <a href="http://jsbin.com/apifuv/edit#preview">here</a>. If you open your developer tools, you’ll see an error that says “undefined is not a function” (or something similar) that appears after the initial alert message.</p>
<p>To make the callback optional, we can just do this:</p>
<div class="dp-highlighter"><ol start="1" class="dp-css"><li class="alt"><span><span>function&nbsp;mySandwich(param1,&nbsp;param2,&nbsp;callback)&nbsp;{&nbsp;&nbsp;</span></span></li><li class=""><span>&nbsp;&nbsp;&nbsp;&nbsp;alert(<span class="string">'Started&nbsp;eating&nbsp;my&nbsp;sandwich.\n\nIt&nbsp;has:&nbsp;'</span><span>&nbsp;+&nbsp;param1&nbsp;+&nbsp;</span><span class="string">',&nbsp;'</span><span>&nbsp;+&nbsp;param2);&nbsp;&nbsp;</span></span></li><li class="alt"><span>&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;(callback)&nbsp;{&nbsp;&nbsp;</span></li><li class=""><span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;callback();&nbsp;&nbsp;</span></li><li class="alt"><span>&nbsp;&nbsp;&nbsp;&nbsp;}&nbsp;&nbsp;</span></li><li class=""><span>}&nbsp;&nbsp;</span></li><li class="alt"><span>&nbsp;&nbsp;</span></li><li class=""><span>mySandwich(<span class="string">'ham'</span><span>,&nbsp;</span><span class="string">'cheese'</span><span>);&nbsp;&nbsp;</span></span></li></ol></div><pre class="css" name="code" style="display: none;">function mySandwich(param1, param2, callback) {
    alert('Started eating my sandwich.\n\nIt has: ' + param1 + ', ' + param2);
    if (callback) {
        callback();
    }
}

mySandwich('ham', 'cheese');
</pre>
<p>Now, since we’re checking to ensure the existence of <code>callback</code>, the function call won’t cause an error without it. You can test this example <a href="http://jsbin.com/aresin/edit#preview">here</a>.</p>
<h2>Make Sure the Callback is a Function</h2>
<p>Finally, you can ensure that whatever value is passed as the third argument is in fact a proper function, by doing this:</p>
<div class="dp-highlighter"><ol start="1" class="dp-css"><li class="alt"><span><span>function&nbsp;mySandwich(param1,&nbsp;param2,&nbsp;callback)&nbsp;{&nbsp;&nbsp;</span></span></li><li class=""><span>&nbsp;&nbsp;&nbsp;&nbsp;alert(<span class="string">'Started&nbsp;eating&nbsp;my&nbsp;sandwich.\n\nIt&nbsp;has:&nbsp;'</span><span>&nbsp;+&nbsp;param1&nbsp;+&nbsp;</span><span class="string">',&nbsp;'</span><span>&nbsp;+&nbsp;param2);&nbsp;&nbsp;</span></span></li><li class="alt"><span>&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;(callback&nbsp;&amp;&amp;&nbsp;typeof(callback)&nbsp;===&nbsp;<span class="string">"function"</span><span>)&nbsp;{&nbsp;&nbsp;</span></span></li><li class=""><span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;callback();&nbsp;&nbsp;</span></li><li class="alt"><span>&nbsp;&nbsp;&nbsp;&nbsp;}&nbsp;&nbsp;</span></li><li class=""><span>}&nbsp;&nbsp;</span></li><li class="alt"><span>&nbsp;&nbsp;</span></li><li class=""><span>mySandwich(<span class="string">'ham'</span><span>,&nbsp;</span><span class="string">'cheese'</span><span>,&nbsp;</span><span class="string">'vegetables'</span><span>);&nbsp;&nbsp;</span></span></li></ol></div><pre class="css" name="code" style="display: none;">function mySandwich(param1, param2, callback) {
    alert('Started eating my sandwich.\n\nIt has: ' + param1 + ', ' + param2);
    if (callback &amp;&amp; typeof(callback) === "function") {
        callback();
    }
}

mySandwich('ham', 'cheese', 'vegetables');
</pre>
<p>Notice that the function now includes a test using the <code>typeof</code> operator, to ensure that whatever is passed is actually a function. The function call has a third argument passed, but it’s not a function, it’s a string. So the test using <code>typeof</code> ensures no error occurs.</p>
<p><a href="http://jsbin.com/ezalew/edit#preview">Here’s a JSBin</a> with a nonfunction argument passed as the callback.</p>
<h2>A Note About Timing</h2>
<p>Although it is true that a callback function will execute last if it is placed last in the function, this will not always appear to happen. For example, if the function included some kind of asynchronous execution (like an Ajax call or an animation), then the callback would execute after the asynchronous action begins, but possibly before it finishes.</p>
<p>Here’s an example that uses jQuery’s <code>animate</code> method:</p>
<div class="dp-highlighter"><ol start="1" class="dp-c"><li class="alt"><span><span class="keyword">function</span><span>&nbsp;mySandwich(param1,&nbsp;param2,&nbsp;callback)&nbsp;{&nbsp;&nbsp;</span></span></li><li class=""><span>&nbsp;&nbsp;&nbsp;&nbsp;alert(<span class="string">'Started&nbsp;eating&nbsp;my&nbsp;sandwich.\n\nIt&nbsp;has:&nbsp;'</span><span>&nbsp;+&nbsp;param1&nbsp;+&nbsp;</span><span class="string">',&nbsp;'</span><span>&nbsp;+&nbsp;param2);&nbsp;&nbsp;</span></span></li><li class="alt"><span>&nbsp;&nbsp;&nbsp;&nbsp;</span></li><li class=""><span>&nbsp;&nbsp;&nbsp;&nbsp;$(<span class="string">'#sandwich'</span><span>).animate({&nbsp;&nbsp;</span></span></li><li class="alt"><span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;opacity:&nbsp;0&nbsp;&nbsp;</span></li><li class=""><span>&nbsp;&nbsp;&nbsp;&nbsp;},&nbsp;5000,&nbsp;<span class="keyword">function</span><span>()&nbsp;{&nbsp;&nbsp;</span></span></li><li class="alt"><span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="comment">//&nbsp;Animation&nbsp;complete.</span><span>&nbsp;&nbsp;</span></span></li><li class=""><span>&nbsp;&nbsp;&nbsp;&nbsp;});&nbsp;&nbsp;</span></li><li class="alt"><span>&nbsp;&nbsp;&nbsp;&nbsp;</span></li><li class=""><span>&nbsp;&nbsp;&nbsp;&nbsp;<span class="keyword">if</span><span>&nbsp;(callback&nbsp;&amp;&amp;&nbsp;</span><span class="keyword">typeof</span><span>(callback)&nbsp;===&nbsp;</span><span class="string">"function"</span><span>)&nbsp;{&nbsp;&nbsp;</span></span></li><li class="alt"><span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;callback();&nbsp;&nbsp;</span></li><li class=""><span>&nbsp;&nbsp;&nbsp;&nbsp;}&nbsp;&nbsp;</span></li><li class="alt"><span>}&nbsp;&nbsp;</span></li><li class=""><span>&nbsp;&nbsp;</span></li><li class="alt"><span>mySandwich(<span class="string">'ham'</span><span>,&nbsp;</span><span class="string">'cheese'</span><span>,&nbsp;</span><span class="keyword">function</span><span>()&nbsp;{&nbsp;&nbsp;&nbsp;</span></span></li><li class=""><span>&nbsp;&nbsp;&nbsp;&nbsp;alert(<span class="string">'Finished&nbsp;eating&nbsp;my&nbsp;sandwich.'</span><span>);&nbsp;&nbsp;</span></span></li><li class="alt"><span>});&nbsp;&nbsp;</span></li></ol></div><pre class="js" name="code" style="display: none;">function mySandwich(param1, param2, callback) {
    alert('Started eating my sandwich.\n\nIt has: ' + param1 + ', ' + param2);
  
    $('#sandwich').animate({
        opacity: 0
    }, 5000, function() {
        // Animation complete.
    });
  
    if (callback &amp;&amp; typeof(callback) === "function") {
        callback();
    }
}

mySandwich('ham', 'cheese', function() { 
    alert('Finished eating my sandwich.');
});
</pre>
<p>And again <a href="http://jsbin.com/abimob/edit#preview">here’s that code live</a>.</p>
<p>Notice that although the callback appears later in source order than the animation, the callback will actually execute long before the animation completes. In this case, solving this problem is easy: You just put the callback execution inside the <code>animate</code> method’s callback function (where it says “Animation complete”).</p>
<p>This doesn’t cover all the details regarding asynchronous functions, but it should serve as a basic warning that callback functions will only execute last as long as all the code in the function is synchronous.</p>
