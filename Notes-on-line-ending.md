# Basics

When you create a Git repository for a 4D project, you may add a [.gitattributes](https://git-scm.com/docs/gitattributes) file.

c.f. see [vdelachaux/4DPop-Git](https://github.com/vdelachaux/4DPop-Git/) for a [basic example](https://github.com/4d-depot/EA_Recipes/blob/master/.gitattributes).

This file helps Git parse and display source code using the most appropriate syntax highlighter and the correct encoding.

The compiler has an option to generate a [symbol file](https://doc.4d.com/4Dv19/4D/19/Compiler-page.300-5416922.en.html) that explains which data type has been selected for each symbol, the amount of memory requires to manage process and interprocess variables (same amount of memory is needed for each process, whether you use the variable or not; the reason why developers today limit the number of process variables in production). another useful piece of information is the thread-safety of each project method and each member function of each class.

**Note**: you can also use [Compile project](https://doc.4d.com/4Dv19/4D/19.6/Compile-project.301-6269659.en.html)

# The symbol file

Since v18.5 Hotfix 1 and v19 (ACI0102014), the symbol file uses UTF-8 encoding with no BOM and `CR` as end of line. 

This configuration is not supported by Git, i.e.

```
+*_symbols.txt    text working-tree-encoding=UTF-8 eol=CR
```

doesn't work (`eol=CR` is the same as `eol=auto`).

c.f. [Configuring Git to handle line endings](https://docs.github.com/en/get-started/getting-started-with-git/configuring-git-to-handle-line-endings)