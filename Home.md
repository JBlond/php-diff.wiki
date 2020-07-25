# PHP-Diff

## Introduction

A comprehensive library for generating differences between two hashable objects (strings or arrays).
Generated differences can be rendered in all the standard formats including:

* Unified
* Context
* Inline HTML
* Side by Side HTML
* Unified HTML
* Unified Commandline colored output

The logic behind the core of the diff engine (ie, the sequence matcher) is primarily based on the Python difflib
package. The reason for doing so is primarily because of its high degree of accuracy.


## Requirements

* PHP 7.2 or greater
* PHP Multibyte String
* [jblond/php-cli](https://github.com/jblond/php-cli)

## Issues and feature requests

If you've found a bug or have an idea for new functionality, 
feel free to report it on the [Issue Tracker](https://github.com/JBlond/php-diff/issues).
Just search upfront for any related issues.

## Output Examples

#### HTML Side By Side

![HTML Side By Side](assets/htmlSideBySide.png "HTML Side By Side")

#### HTML Side By Side Dark Theme

![HTML Side By Side Dark Theme](assets/htmlSidebySideDarkTheme.png "HTML Side By Side Dark Theme")

#### HTML Inline

![HTML Inline](assets/htmlInline.png "HTML Inline")

#### HTML Unified

![HTML Unified](assets/htmlUnified.png "HTML Unified")

#### Text Unified

![Text Unified](assets/textUnified.png "Text Unified")

#### Text Context

![Text Context](assets/textContext.png "Text Context")

#### Console Unified

![Console Unified](assets/textUnifiedCli.png "Console Unified")
