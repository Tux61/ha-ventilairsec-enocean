# Changelog

## 1.1.5

- La valeur demandée reste affichée jusqu'à 11 minutes (au lieu de 3) : la VMI
  n'envoie une série complète que toutes les 10 minutes, et l'add-on signalait à
  tort une valeur refusée.
- Préchauffage résistance à 0 (MIN) : la VMI renvoie 4, ce qui est désormais
  reconnu comme une confirmation. Précision ajoutée dans la documentation.

## 1.1.4

- Réglages (préchauffage, température max de soufflage, Hydro'R) : la commande n'est
  émise qu'après 2 secondes sans nouveau changement. Un curseur envoyait chaque
  valeur intermédiaire à la VMI, qui restait parfois sur l'une d'elles.
- La valeur demandée reste affichée jusqu'à ce que la VMI la confirme (au plus
  3 minutes) : la trame qui suit une commande donne encore l'ancienne valeur et
  faisait sauter le curseur. Une valeur refusée par la VMI est signalée dans le
  journal, puis la valeur réelle s'affiche.

## 1.1.3

- Réglage *Préchauffage Hydro'R* limité à 20 °C (au lieu de 28) : la VMI refuse
  toute consigne plus haute et reste à 20 °C (constaté sur une PureVent,
  logiciel 6.4).

## 1.1.2

- Les espaces avant ou après une valeur (souvent ramenées par un copier-coller) sont
  acceptées et retirées : elles bloquaient l'enregistrement des identifiants et
  faussaient les ports.

## 1.1.1

- Lecture du Base ID réessayée une fois sans réponse : juste après l'ouverture du
  port par ser2net, la première commande peut se perdre. Le retour sur le port
  principal ne prend plus 5 minutes de trop après un redémarrage de la passerelle.

## 1.1.0

- `serial_port` accepte `socket://IP:port` : module EnOcean partagé sur le réseau par
  ser2net, par exemple celui d'une VMI Link Box placée près de la VMI (voir
  *La Link Box comme antenne réseau* dans la documentation).
- En mode réseau, reconnexion après 10 minutes sans aucune donnée (passerelle
  redémarrée sans fermer la connexion).
- Nouvelle option `fallback_port` : port de secours utilisé après trois connexions
  ratées sur le premier, avec retour automatique dès que celui-ci répond (vérifié
  toutes les 5 minutes). Le capteur *Problème clé EnOcean* reste levé tant que
  l'add-on tourne sur le port de secours.
- Sans `sender_id`, chaque clé émet avec son propre Base ID.

## 1.0.0

Première version publique. Développée en octobre 2026 pour remplacer une VMI Link
Box (Jeedom) sur une VMI PureVent, et testée sur cette seule installation.
