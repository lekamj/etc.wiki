1. Get git completion bash with command
```sh
curl https://raw.githubusercontent.com/git/git/master/contrib/completion/git-completion.bash -o ~/.git-completion.bash
```
2. Next add the following lines on your .bash_profile
```sh
if [-f ~/.git-completion.bash ]; then
  .~/.git-completion.bash
fi
```