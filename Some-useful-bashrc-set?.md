There are many useful `bashrc` set which can greatly improve our working efficiency

- alias set:

```bash
## fast config 
alias profileconfig="sudo gedit /etc/profile"
alias bashconfig="code ~/.bashrc"  # 'code' refer to vscode
alias zshconfig="code ~/.zshrc"  # 'code' can be set to another editor
## fast source
alias source_profile="source /etc/profile"
alias source_bash="source ~/.bashrc"
alias source_zsh="source ~/.zshrc"
## probe some value
alias probe_gpu="watch -n 10 nvidia-smi"
alias probe_cuda="cat /usr/local/cuda/version.txt"
alias probe_sshkey="cat ~/.ssh/id_rsa.pub"
```