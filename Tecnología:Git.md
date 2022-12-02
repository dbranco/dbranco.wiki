En está sección compartiré todo aquello que normalmente uso para trabajar con git, desde trucos a herramientas.

## SSH con diferentes keys

Por veces es necesario tener más de un par de llaves  en tu máquina, lo que conlleva a tener diferentes nombres y la necesidad de usarlas en git. Hay varios trucos para ello, como configurar un archivo .ssh/config, pero a mi me gusta utilizar el [core.sshComands de git](https://git-scm.com/docs/git-config#Documentation/git-config.txt-coresshCommand)
  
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

## Usando plugins de ZSH para GIT

Desde que trabajo con VW SDC he encontrado muy útil una herramienta que me fue presentada. La "shell" ZSH tiene una funcionalidad super buena que son los plugins, no son mas que una recopilación de aliases que estandarizan tu modo de trabajar día a día. Para dar unos ejemplosde alias que acostumbro ejecu:

- **gupa**: actualiza mi repositorio local con los últimos cambios del repositorio remoto y pone mis ultimos "commits" al principio de la línea temporal
- **gaa**: es un git add all
- **gst**: es un git status
- **glog**: es un git log formateado de forma simple
- **gc**: es un git commit
- **gp**: es un git push
- **gcl**: es un git clone con recursividad de submodulos


Estos son un ejemplo rápido de los alias, para mas información de los alias y ZSH puedes [visitar esta sección](./Tecnología%3ALinux%3AZSH).

## Commits con diseños (gitmoji)

Esta claro que las personas tienden a tener mapas mentales para hacer asociaciones de aspectos diarios en sus vidas. Basados en esto podemos usar una herramienta que puede ser muy útil entre equipos multidisciplinares. Gitmoji es un comando que instala un git hook para ser ejecutado antes de escribir un mensaje de commit y pedir al desarrollador un icono que más se adapte al tipo de commits que se está haciendo, [aquí](https://gitmoji.dev/) tienes un ejemplo de sus emojis

Para instalarlo basta ejecutar `npm i -g gitmoji-cli` y luego en el directorio del repositorio puedes ejecutar `gitmoji -i`, si quieres desctivar esta funcionalidad siempre puedes ejecutar `gitmoji -r` y el hook será desactivado.