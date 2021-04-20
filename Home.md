<p><img src="https://github.com/Naategh/PyCk/raw/master/logo.jpeg" alt="logo.jpeg"></p>
<h2>
<a id="user-content-what-is-PyScripts" class="anchor" href="#what-is-PyScripts" aria-hidden="true">
</a>What is PyScripts?</h2>
<p>PyScripts is a simple project contains some useful and simple python scripts that may be helpful in penetration testing.
This project can be used for learning scripting with Python and creating simple pentesting tools.
I used different and multiple ways by using different libraries to show how we can program a script with different libraries. That may help beginners to learn different libraries and their usage.</p>
<h2>
<a id="user-content-how-we-can-use-it" class="anchor" href="#how-we-can-use-it" aria-hidden="true">
</a>How we can use it?</h2>
<p>I included different categories on the last release for ease of use. Each directory/category contains some scripts related to that category, In each directory, you'll find a <code>README.md</code> file that describes the usage of each script.
For a better understanding of any script, you can take a look at the comments in that script so you can understand what it does.</p>
<h2>
<a id="user-content-some-notes-about-writing-reusable-code" class="anchor" href="#some-notes-about-writing-reusable-code" aria-hidden="true">
</a>Some notes about writing reusable code</h2>
<p>Writing your own code and tools is good, but writing code and tools that
can also be useful as modules too, not just standalone tools are better.
The simplest way to do this is to implement the main logic of a program in
a function and then create a <code>main()</code> function that does argument parsing and
passing to the logic function.
For example</p>