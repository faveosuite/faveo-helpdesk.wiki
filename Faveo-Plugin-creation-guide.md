# Introduction

Faveo is providing option to create plugins. Before creating plugin you should understand how plugin system is working. Faveo plugin is similar to Laravel packages. The only difference is it doesn’t have composer update option.

In app/Plugins has one ServiceProvider.php that is extend to \Illuminate\Support\ServiceProvider. 
