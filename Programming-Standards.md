<h2>Overview</h2>
While programming we need to follow guidelines, here are some guidelines.

These guidelines are in general for PHP, HTML and Android development.

<b><i>"Give me six hours to chop down a tree and i will spend the first four sharpening the axe" - Abraham Lincoln</i></b>
<h2>Requirement Manual</h2>
Planning, organisation and teamwork are key to success.

Before starting any project following should be done
<ol>
 	<li><strong>Requirement manual:</strong> A detailed requirement manual needs to be prepared explaining the project/module, flow and all the screens/modules, Screenshots should be put in this manual</li>
 	<li><strong>Wireframes:</strong> Make wireframes of all the screens using some tools like Pencil Project</li>
 	<li><strong>HTML Prototype:</strong> HTML Prototype needs to be build with dummy content which will give us the idea how the project will look like</li>
 	<li><strong>Database design:</strong> Database needs to be designed and put on paper with explanation</li>
</ol>
<b><i>"Here lies the difference between productivity and busyness. Don't just get busy. Get busy doing the RIGHT THINGS. What do you need to get busy doing today?"</i></b>
<h2>Exception handling</h2>
<ol>
 	<li>Try Catch Block: User try catch block in all the pages in the program, Pass the system default error message to the notification block on the user panel. If you can imagine the cases for exceptions, change the error message being passed to user so the user can understand where i the mistake</li>
 	<li>Default error pages: 404, 500 error custom pages to be created according to theme style</li>
 	<li>Disable debugging: In live environment debugging should always be disabled</li>
</ol>
<h2>Error Logging</h2>
We are using <a href="https://www.bugsnag.com/">Bugsnag</a> to track bugs/error logs. Make sure in your code Bugsnag is integrated and Try Catch block report is sent to Bugsnag wherever required.
<ol>
 	<li>Setting page: Administrator should be able to choose
<ol>
 	<li>if error should be logged or not</li>
 	<li>If error should be logged in database or file system</li>
 	<li>Should error log of e.g 30 days before should get cleared automatically</li>
 	<li>Button to clear error log</li>
 	<li>Email Error log: Admin can choose if error log can be emailed on daily basis or as and when it occurs, Admin can also define email address where the error log should be emailed</li>
</ol>
</li>
 	<li>Default error pages: 404, 500 error custom pages to be created. If for any reason bug/exception occurs in the code client should see custom error pages and at the same time bug should be reported to Bugsnag.</li>
 	<li>Disable debugging: In live environment debugging should always be disabled</li>
</ol>
<h2>Audit Log</h2>
Every single click, action, event in the system has to be logged.
<ol>
 	<li>Setting page: Administrator should be able to choose
<ol>
 	<li>if audit log should be logged or not</li>
 	<li>If audit log should be logged in database or file system</li>
 	<li>Should audit log of e.g 30 days before should get cleared automatically</li>
 	<li>Button to clear audit log</li>
</ol>
</li>
</ol>
<h2>Test Driven Development</h2>
Search on Google about test driven development, read more about it.
<h2>Unit Testing</h2>
Use PHPunit, JUnit test, don't miss this at any cost, no matter how much time consuming it is.

Testers will not test the code which doesn't have Unit test cases.
<h2>Codeception - PHP</h2>
Use Codeception wherever you can. Details <a href="https://codeception.com/for/laravel">https://codeception.com/for/laravel</a>

This is something currently we are not using but would like to test and use in the future
<h2>PHP Stan</h2>
Details: <a href="https://github.com/phpstan/phpstan">https://github.com/phpstan/phpstan</a>

This is something currently we are not using but would like to test and use in the future
<h2>Dusk Cases - Laravel</h2>
Write Dusk cases in Laravel
<h2>Manual testing</h2>
Manual testing to be done by tester after unit testing is complete. It's the duty of developer to get his code tested by tester
<h2>Test cases</h2>
Test cases to be written before starting development. Developer/testers needs to write these cases in consultation with each other
<h2>Codacy</h2>
We use Codacy for all code reviewed <a href="https://www.codacy.com/">https://www.codacy.com/</a> Every single line of code written has to be reviewed by another team members, no code should be committed and made part of release without review at any cost. It is duty of developer to get his code reviewed.
<h2>PSR/Fig Standards for PHP</h2>
Use PSR/FIG Standards
<h2>HTML/CSS Standards</h2>
All HTML/CSS should be W3C validated
<h2>GIT</h2>
<ol>
 	<li>Daily code needs to be pushed to Git.</li>
 	<li>We use <a href="https://github.com/">Github</a></li>
</ol>
<h2>Database design</h2>
<ul>
 	<li><strong>Primary Key:</strong> Primary key to be set for every table</li>
 	<li><strong>Foreign Key:</strong> Wherever required foreign key relationship should be set</li>
 	<li><strong>Database design:</strong> Database design to be completed before starting programming/development</li>
 	<li><strong>Database ER Diagram:</strong> ER diagram to be made once Database design is complete</li>
 	<li><strong>SQL Tuning or SQL Optimization:</strong> Optimise the query, avoid using select * statements</li>
 	<li><strong>Laravel supported DB:</strong> The code should work on all Laravel supported databases. Always use Eloquent in the code, don't write mysql or database specific query in the code</li>
</ul>
SQLite database used in Android
<h2>Code Commenting</h2>
<ul>
 	<li><strong>Human Understandable:</strong> Comment Should be human understandable</li>
 	<li><strong>PHP/Android/Java Standards:</strong> Code commenting standards/keywords should be followed</li>
 	<li><strong>Documentation:</strong> After the project is completed a developer documentation should be generated using various IDE plugins from these comments.</li>
</ul>
<h2>References</h2>
<ul>
 	<li><a href="http://www.codeception.com">www.codeception.com</a></li>
 	<li><a href="http://www.php-fig.org">www.php-fig.org</a></li>
 	<li><a href="http://plugins.netbeans.org/plugin/34676/php-apigen-api-documentation-generator">http://plugins.netbeans.org/plugin/34676/php-apigen-api-documentation-generator</a></li>
 	<li><a href="https://netbeans.org/kb/docs/php/screencast-phpdoc.html">https://netbeans.org/kb/docs/php/screencast-phpdoc.html</a></li>
 	<li><a href="https://validator.w3.org/">https://validator.w3.org/</a></li>
 	<li><a href="https://jigsaw.w3.org/css-validator/">https://jigsaw.w3.org/css-validator/</a></li>
 	<li><a href="https://github.com/squizlabs/PHP_CodeSniffer">https://github.com/squizlabs/PHP_CodeSniffer</a></li>
 	<li><a href="https://github.com/FriendsOfPHP/PHP-CS-Fixer">https://github.com/FriendsOfPHP/PHP-CS-Fixer</a></li>
 	<li><a href="http://beginner-sql-tutorial.com/sql-query-tuning.htm">http://beginner-sql-tutorial.com/sql-query-tuning.htm</a></li>
 	<li><a href="http://travis-ci.org/">http://travis-ci.org/</a></li>
 	<li><a href="http://scrutinizer-ci.com/">http://scrutinizer-ci.com/</a></li>
 	<li><a href="http://styleci.io/">http://styleci.io/</a></li>
 	<li><a href="http://www.squizlabs.com/">http://www.squizlabs.com/</a></li>
 	<li><a href="https://try.crashlytics.com">https://try.crashlytics.com</a></li>
 	<li><a href="https://firebase.google.com/docs/cloud-messaging/">https://firebase.google.com/docs/cloud-messaging/</a></li>
 	<li><a href="https://source.android.com/source/code-style.html">https://source.android.com/source/code-style.html</a></li>
 	<li><a href="https://google.github.io/styleguide/javaguide.html">https://google.github.io/styleguide/javaguide.html</a></li>
 	<li><a href="http://geosoft.no/development/javastyle.html">http://geosoft.no/development/javastyle.html</a></li>
 	<li><a href="https://github.com/phpstan/phpstan">https://github.com/phpstan/phpstan</a></li>
</ul>
<h2>Software</h2>
We prefer using following software
<ul>
 	<li>Netbeans IDE</li>
 	<li>Wamp/AMPPS</li>
 	<li>Adobe Dreamweaver or Brackets</li>
 	<li>SQLYog</li>
 	<li>MySQL Workbench</li>
 	<li>Composer</li>
 	<li>Adobe Photoshop</li>
 	<li>Filezilla</li>
 	<li>Github Desktop or Source Tree desktop GUI client</li>
 	<li>Android Studio</li>
</ul>