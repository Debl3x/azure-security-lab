# Week 02 — Session 01 : commandes observées

Ces commandes correspondent aux vérifications visibles dans les captures de la session 1. Le déploiement et la configuration réseau ont été réalisés depuis **Azure Portal** ; aucune commande de création Azure CLI n'est attestée par les captures.

## Vérifier les interfaces réseau Linux

```bash
# Sur TestVM1
ifconfig

# Sur TestVM2
ifconfig
```

Adresses privées observées : `10.20.20.4` et `10.20.20.5`.

## Vérifier le DNS privé et le trafic entre les VM

```bash
# Depuis TestVM1
ping TestVM2.contoso.com
nslookup TestVM2.contoso.com

# Depuis TestVM2
ping TestVM1.contoso.com
nslookup TestVM1.contoso.com
```

Les `nslookup` ont renvoyé les adresses privées attendues, et les `ping` ont réussi dans les deux sens.

## Vérifier le peering (avant / après)

```bash
# Depuis TestVM1 vers ManufacturingVM
ping 10.30.10.4

# Depuis ManufacturingVM vers TestVM1
ping 10.20.20.4
```

- **Avant peering :** 100 % de perte sur les captures.
- **Après peering :** réponses ICMP et 0 % de perte sur les captures.

**Limite :** un échec ICMP isolé ne permet pas d'identifier à lui seul la cause (route, NSG, pare-feu invité, etc.). Ici, les écrans du peering fournissent le contexte du changement réseau.
