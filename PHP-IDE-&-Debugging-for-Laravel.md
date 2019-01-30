<h2>Overview</h2>
A coding standards document tells developers how they must write their code. Instead of each developer coding in their own preferred style, they will write all code to the standards outlined in the document. This makes sure that a large project is coded in a consistent style — parts are not written differently by different programmers. Not only does this solution make the code easier to understand, it also ensures that any developer who looks at the code will know what to expect throughout the entire application.
<h2>Introduction</h2>
Coding standards, sometimes referred to as programming styles or coding conventions, are a very important asset to programmers. Unfortunately, they are often overlooked by junior as well as some program developers due to the fact that many of the recommended coding standards do not actually affect the compilation of the code itself

The best applications are coded properly. This sounds like an obvious statement, but here  'properly' means that the code not only does its job well, but is also easy to add to, maintain and debug.

As PHP developers, we need to define and adhere to a coding style not because one is better than another but because we need a standard by which to collaborate.
<h2>Why do I need to follow coding standards?</h2>
Well this is the question which comes in our mind every time we write code. We just want to write a code that performs the required action. But to answer that question I'd like you to answer following questions-
<ol>
 	<li >Can you actually read the code? Is it spaced out clearly?
<ul>
 	<li >Do you separate blocks of code into 'paragraphs' so that different sections are easily defined?</li>
 	<li >Are you using indentation to show where control structures (if, else, while and other loops) begin and end, and where the code within them is?</li>
 	<li >Are your variable naming conventions consistent throughout the code and do they briefly describe that data that they'll contain?</li>
 	<li >Are functions named in accordance with what they do?</li>
</ul>
</li>
 	<li >If you come back to the code in a few weeks or months, will you be able to work out what's happening without needing to look at every line?</li>
 	<li >How are you commenting the work?</li>
 	<li >Can a new member in your team understand your code without scratching his head?</li>
</ol>
If you are not able to answer any of the above questions positively then it's time to change your habit and start writing code following some coding standard.
<h2>PHP CODING STANDARDS</h2>
Like all other programming languages php also has some coding standards which help programmers to write clean and easy to understand codes. Below is the list of coding standard followed by php developers.
<ol>
 	<li ><a href="https://pear.php.net/manual/en/standards.php">PEAR PHP</a></li>
 	<li ><a href="http://www.php-fig.org/psr/psr-0/">Autoloading Standard(PSR-0)</a></li>
 	<li ><a href="http://www.php-fig.org/psr/psr-1/">Basic coding standard (PSR-1)</a></li>
 	<li ><a href="http://www.php-fig.org/psr/psr-2/">Coding Style Guide(PSR-2)</a></li>
</ol>
<h2>Basic code standard you should follow</h2>
<h3>1. Naming convention</h3>
Name your variables/functions and classes in a proper way so that one can easily understand the purpose of them.

<strong>e.g</strong>
```
class Calculator

{  

  public function addXandY()

  {

      //method for adding two variables.

  }

}
```
<ul>
 	<li >Variables - all small case with underscore separator.
<ul>
 	<li >eg variable_name or name</li>
</ul>
</li>
 	<li >Constants-Class constants MUST be declared in all uppercase with underscore separators. CONSTANT_NAME</li>
 	<li >Functions- use camel case. First word should start with small letter after that all words should start with capital letter.
<ul>
 	<li >e.g- function , functionName, functionNameFunction</li>
</ul>
</li>
 	<li >Classes- Class name should start with capital letter. All words in class should start with capital letter.
<ul>
 	<li >e.g- ClassName, ClassNameClass</li>
</ul>
</li>
</ul>
<h2>2. Line indentation</h2>
Use 4 spaces for indentation instead of tab.
<h3>3.</h3>
If file contains only php code then you should skip using "?&gt;" at the end of the file.
<h3>4.</h3>
Php files must have one blank line at the end of file.
<h3>5.</h3>
opening brace for classes and functions must go on the next line of declaration and closing brace must go on the next line of body

<strong>e.g</strong>
```
class ClassName

{

   function functionName()

  {

          //function body

  }

   //body   

}
```
<h3>6.</h3>
Opening brace for control structures like if/else ,for, while etc. must be on the same line and closing brace must go on the next line of body.

<strong>e.g</strong>

```
if (a&gt;b) {

//do someting

} else {

//do something

}
```
<h3>7.</h3>
There must be a blank space between parenthesis of control structure and control structure keyword. but in function there must not be a blank space between parenthesis and function name.

<strong>e.g</strong>
<pre class="EnlighterJSRAW" data-enlighter-language="php">function functionName(arguments)

if (condition) {</pre>
<h3>8.</h3>
Use proper indentation in your code, it increases readability of your code.
<h3>9.</h3>
Each line must have one statement only. And line must not be longer than soft limit (120 characters) if line exceeds this limit it is better to break it into two or more lines.
<h2>Recommendation</h2>
All php developers are advised to follow coding standards. It will be annoying in starting but once you start writing clean code, your code will be more efficient, readable/understandable and easy to modify for changes in future.

Spend 10 minutes everyday to read these standards. Learn them and next time you write your code follow these standards.

There are various tools available which inspect your code against defined coding standards in php. Use these tools to check your code and fix coding standards in your code.

IDE likes Sublime and NetBeans have plugins which checks your code against coding standard and indicate errors in your code at the time of development. Use these IDEs and integrate these plugins so that you can write code that follows php coding standards.
