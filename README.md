# SSH WiFi Unitree G1 — Problème & Solution

Documentation du problème récurrent de connexion SSH en WiFi sur le G1, rencontré et re-rencontré sur plusieurs sessions de travail.

## 🔌 Informations de connexion connues

| Méthode | IP | Identifiants | Fiabilité |
|---|---|---|---|
| **Ethernet (RJ45)** | `192.168.123.164` | `unitree` / (mot de passe du robot) | ✅ Stable |
| **WiFi** (réseau `NOM_DU_WIFI`) | `192.168.0.128` | `unitree` / (mot de passe du robot) | ❌ Instable |

MAC du robot sur `wlan0` : `94:ba:06:f8:17:3f`

> **Règle d'or** : toujours garder un accès RJ45 disponible — c'est la seule connexion fiable pour aller réparer le WiFi depuis l'intérieur du robot quand il est en panne.

## ❌ Symptôme

```bash
ssh unitree@192.168.0.128
# → "Destination Host Unreachable" ou "No route to host"
```
Le robot semble injoignable en WiFi, alors qu'il est bien allumé et connecté au réseau.

## 🔍 Cause racine identifiée

Ce n'est **pas** un problème de WiFi en lui-même : le robot est réellement connecté et fonctionnel sur le réseau. Le blocage vient d'une **entrée ARP incomplète** — les autres appareils (PC, téléphone) n'ont pas la correspondance IP↔MAC du robot à jour dans leur cache ARP, donc ils ne savent pas lui router les paquets.

Confirmation du diagnostic :
```bash
# Depuis le robot en RJ45, vérifier qu'il voit sa passerelle
ping -c 3 192.168.0.1
# Si ça répond → le WiFi fonctionne, c'est bien un problème ARP côté réseau
```

## ✅ Solutions

### 1. Contournement immédiat (depuis le PC/téléphone qui n'arrive pas à joindre le robot)

```bash
sudo arp -s 192.168.0.128 94:ba:06:f8:17:3f
```
Force l'entrée ARP manuellement. Fonctionne à chaque fois mais à refaire après chaque coupure.

### 2. Fix permanent — au démarrage du robot (crontab sur le G1)

Se connecter d'abord en RJ45 (seule connexion fiable pour intervenir) :
```bash
env -i HOME=$HOME PATH=/usr/bin:/bin ssh unitree@192.168.123.164
# mot de passe : (celui du robot)
```
> Le `env -i ... PATH=/usr/bin:/bin` contourne un conflit OpenSSL connu entre conda et le SSH système.

Puis ajouter au crontab du robot :
```bash
sudo crontab -e
```
```
@reboot sleep 15 && sudo arping -A -I wlan0 -c 5 192.168.0.128
```
Cela réannonce automatiquement le robot sur le réseau à chaque démarrage.

**Vérifier que la ligne est bien en place :**
```bash
sudo crontab -l
```

### 3. Fix robuste — monitoring continu (recommandé si le WiFi coupe sans reboot)

Le `@reboot` seul ne couvre pas les micro-coupures WiFi en cours d'utilisation. Pour une annonce ARP régulière peu importe ce qui se passe :
```
*/5 * * * * sudo arping -A -I wlan0 -c 3 192.168.0.128 >> /var/log/arping_g1.log 2>&1
```

### 4. Fixer l'IP WiFi en statique (évite qu'elle change au reboot)

```bash
sudo nmcli connection modify "NOM_DU_WIFI" \
  ipv4.method manual \
  ipv4.addresses 192.168.0.128/24 \
  ipv4.gateway 192.168.0.1 \
  ipv4.dns "8.8.8.8 8.8.4.4"

sudo nmcli connection up "NOM_DU_WIFI"
```

## 📝 Checklist de dépannage rapide

1. RJ45 disponible et accessible (`192.168.123.164`) ?
2. `ip a show wlan0` sur le robot → une IP `192.168.0.128/24` en `state UP` ?
3. `ping 192.168.0.1` depuis le robot → répond ?
4. `sudo arp -s 192.168.0.128 94:ba:06:f8:17:3f` côté PC → débloque immédiatement ?
5. `sudo crontab -l` sur le robot → la ligne `@reboot ... arping` est-elle présente ?

## 📌 Conclusion

D'après l'expérience accumulée sur ce projet, le WiFi natif du SDK G1 reste **expérimental et sujet à coupures**. Pour un usage critique ou en démo publique, le RJ45 (ou un adaptateur USB-Ethernet) reste la connexion de référence — le WiFi est pratique pour un accès occasionnel (consultation de fichiers, debug léger) mais ne doit pas être le seul canal pour piloter le robot en production.
