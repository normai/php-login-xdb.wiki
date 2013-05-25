Currently there's the idea of having 3-4 different version of the script, each one useful for a special use case. If you have suggestions, please post them under the already existing text. From time to time I will reorganize this files. Btw: Does github have something like a thread/discussion feature ?

###1-minimal###
Reduced to the max, only the most necessary functions. Useful for people who want to setup a quick login system. The registration process has it's own class, views and files, so it can be simply deactived/deleted or completely split from the login system. Useful for people who want to have full control WHO will register (non-public company tools for example).

###2-advanced###
Same codebase/structure like minimal, but full of features: email verification, captchas, editing, etc. This would be the most used version, as it's [in my opinion] the typical use case for a public web application.
There's the idea to give developers the possibility to turn off features, so this should be as modular as possible.

###3-styled###
Same like 2-advanced, but with ready-to-go stylings, css, javascript, maybe different themes, etc.

###4-professional###
Same like 2-advanced/3-styled, but the entire code is organized in a very professional way. Classic MVC structure, bootstrap file, everything should be PSR-0/1/2/3 compilant and coded in the most modern way possible, but still 100% compatible with PHP 5.3 and PHP 5.4 !