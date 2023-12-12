### Serial debug connexion
Pour se connecter au port debug de la PowerVault : 
```
sudo cu -l /dev/ttyS0 -s 38400
```
une fois connecté, taper `devils` pour avoir la liste des commandes


### Script maison pour baisser la vitesse des ventilos
```
# Libération du port ttyS0 si occupé
[ -e /var/lock/LCK..ttyS0 ] && rm /var/lock/LCK..ttyS0

# Configuration du port ttyS0
stty -F /dev/ttyS0 speed 38400 ixon ixoff -parenb raw

# Envoi de la commande set_speed sur le port ttyS0
echo -ne "set_speed 15\n\r" > /dev/ttyS0
```