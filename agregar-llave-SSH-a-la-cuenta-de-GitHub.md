Generar la llave con base en el correo 
```ssh-keygen -t ed25519 -C correo@gmail.com

 ssh-keygen -t ed25519 -C correo@gmail.com
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/user/.ssh/id_ed25519): 
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/user/.ssh/id_ed25519.
Your public key has been saved in /home/user/.ssh/id_ed25519.pub.
The key fingerprint is:
SHA256:weLzFmX4R6RN5GGEsK7nmYiId/BFa6I9sRVyiTb9LG4 correo@gmail.com
The key's randomart image is:
+--[ED25519 256]--+
|        .. +B    |
|       . o.B .   |
|     o..= + +    |
|    =.*o = .     |
|   . =o=S . .    |
|  . o *+o. .     |
|   = O..+        |
| .o.*.E= o       |
|.....o. +        |
+----[SHA256]-----+
```

Verificar la existencia de las llaves

```val "$(ssh-agent -s)"
Agent pid 16287
```

Agregar la llave privada geneada al agente ssh-agent

```ssh-add ~/.ssh/id_ed25519```

Instalar el cliente para copiar el contnido de la llave privada al clipboard
```
sudo apt-get update
sudo apt-get install xclip
xclip -selection clipboard < ~/.ssh/id_ed25519.pub
```

Acceder a la cuenta Github, Seleccionar "settings" en el menú que aprece al sellecionar la imagen del perfil.

Seleccionar la opción SSH and GPC Keys

Seleccionar el botón "New SSH Key

Asignar "SSH Key" en el título y pegue el contenido almacenado en el clipboard.
