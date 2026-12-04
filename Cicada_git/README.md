# Cicada Write Up

**No distribuir mientras la máquina esté activa**

**Créditos al creador de la máquina: theblxckcicada**

Cicada es una máquina Windows que presenta las siguientes configuraciones:

## Acceso Inicial 

1. Acceso anónimo a un share SMB
2. Lectura de contraseñas en texto claro
3. Prácticas inseguras por parte de usuarios

## Escalada de privilegios

1. Privilegios altos a una cuenta regular de usuario (SeRestorePrivilege y SeBackupPrivilege)

