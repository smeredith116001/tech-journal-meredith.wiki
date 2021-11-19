*Challenge 1 (80 Points): Build a simple PHP Shell that allows command execution through GET request

*/var/www/html is the default web directory for Apache in CentOS

*Create a php file that will use the "system" function for commands passed through GET parameters

*This can be a simple 1-line script
*<?php is the opening tag for php scripts. ?> is the closing tag.

*$_GET is the built-in PHP variable for URL parameters passed through GET requests

*e.g. if url was http://www.test.com/test.php?name=cyber
 than $_GET['name']   would be cyber

*system() function - will run the system command within the ()

*Use a browser to see if you can execute "cat /etc/passwd" through the php file.

*Remember - you can't send "spaces" through a URL, so need to use %encoding

*Try other commands!
