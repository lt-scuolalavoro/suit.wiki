## Git Bash
To add a co-author in a commit you need to follow this steps : 
* Get the commit co-author's github email;
* Add the changes to the commit with `git add .` or `git add namefile`
* Now create the commit and add after the title 2 spaceline and add `Co-authored-by: name <name@example.com>`
  
  **Remember to close the double quote**
* Push commit

### Example
```
git commit -m "Title.


Co-authored-by: name <name@example.com>
Co-authored-by: another-name <another-name@example.com>"
```

# Git Kraken

Add to the description `Co-authored-by: name <name@example.com>`

### Image Example

![](https://support.gitkraken.com/img/documentation/working-with-files/commits/co-author.png)