## Passo 1 - Installare Python
La versione di Python consigliata è la 3.5.4, scaricabile [qui](https://www.python.org/ftp/python/3.5.4/python-3.5.4.exe).

Durante l' installazione di Python, assicurarsi di barrare le due opzioni in basso (Install launcher for all users e add to PATH)

# ![flag python](https://image.prntscr.com/image/4gV4jwNRR1m5TDOB1_k8ew.png)

## Passo 2 - Installare Git
Scaricare l' ultima versione di Git da [qui](http://gitforwindows.org/).
Durante l' installazione di Git, selezionare le seguenti opzioni:

1. Use Git from Git Bash only

![gitbash](https://image.prntscr.com/image/fxV5NtwbQdOJ4XeBUYMHqg.png)


2. Checkout Windows-style, commit Unix-style endings

![style](https://image.prntscr.com/image/ZliTr75kT4OHhWmmW6LBxg.png)


3. Use MinTTY (the default terminal MSYS2)

![term](https://image.prntscr.com/image/BkxlKCqmQUGOFxm9AGBNLQ.png)


## Passo 3 - Installare i pacchetti
Apri terminale ed esegui questo comando: `python3.5 -m pip install --upgrade -r requirements.txt`


## Passo 4 - Clonare il bot
Crea una cartella dedicata al bot, premi il tasto destro e clicca "Git Bash here".
Nella finestra comparsa inserire
`git clone https://github.com/francescolf/classeviva-discordbot.git -b master`

Puoi clonare il bot anche navigando nella cartella con il prompt dei comandi con `cd <percorso>` e infine `git clone https://github.com/francescolf/classeviva-discordbot.git -b master`
