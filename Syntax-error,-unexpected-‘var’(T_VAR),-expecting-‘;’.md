**Error Message:** Syntax error, unexpected ‘var’(T_VAR), expecting ‘;’

Currently our template is using <% %> tags which can be executed as ASP tags by php and will result in an php error

Before installtion Faveo in PHP.INI file disable the asp tags

ASP Tags can also be diabled in the .htaccess file