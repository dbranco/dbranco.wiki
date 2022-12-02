# Trucos y Consejos

- **_SSH con diferentes keys_**: por veces es necesario tener más de un par de llaves  en tu máquina, lo que conlleva a tener diferentes nombres y la necesidad de usarlas en git. Hay varios trucos para ello, como configurar un archivo .ssh/config, pero a mi me gusta utilizar el [core.sshComands de git](https://git-scm.com/docs/git-config#Documentation/git-config.txt-coresshCommand)
  
>  **Uso al clonar:**
>  ```
>   git clone -c core.sshCommand="ssh -i ~/.ssh/your-ssh-fileName" <YOUR_GIT_REPO>
>  ```
>

>  **Uso cuando ya existe el repositroio clonado:**
>  ```
>   git config --local core.sshCommand="ssh -i ~/.ssh/your-ssh-fileName"
>  ```
>