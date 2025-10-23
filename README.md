## LAB ORIGIS

## PASO 1
-   git config --global user.name "Tu Nombre"
-   git config --global user.email "correo@correo.com"

# PASO 2
-   ssh-keygen -t ed25519 -C "correo@correo.com"

# PASO 3
-   sc config ssh-agent start= auto
-   net start ssh-agent
-   ssh-add %USERPROFILE%\.ssh\id_ed25519

# PASO 4
-   type %USERPROFILE%\.ssh\id_ed25519.pub | clip

# PROBAR QUE FUNCIONA
-   ssh git@github.com -T

