## Useful .gitplusrc

```
post-init:
  '*':
    - git config core.ignorecase false
post-clone:
  '*':
    - git config core.ignorecase false
  gitlab.company.com:
    - git config user.name nick
    - git config user.email nick.name@company.com
pre-commit:
  '*':
    - jshint .
post-add:
  '*':
    - git status
post-reset:
  '*':
    - git status
post-mv:
  '*':
    - git status
```

## Reference

* [Is it possible to clone git config from remote location?](http://stackoverflow.com/questions/6547933/is-it-possible-to-clone-git-config-from-remote-location)  
* [Is it possible to override git command by git alias?](http://stackoverflow.com/questions/3538774/is-it-possible-to-override-git-command-by-git-alias)
* [自定义 zsh 自动补全功能初探 - BheHonTyu's Blogging](http://blog.bhe.me/blog/2014/03/17/first-step-on-writing-zsh-completion-functions/)
* [c - Parse string into argv/argc - Stack Overflow](http://stackoverflow.com/questions/1706551/parse-string-into-argv-argc)