# Kubernetes Namespaces et ResourceQuotas

Ce projet crée des namespaces et définit des resources quotas pour trois équipes (a, b, c).

Pour chaque équipe, le ResourceQuota limite :

- Le nombre total de pods à 5
- La requête totale de CPU à 2 CPU
- La limite totale de CPU à 4 CPU
- La requête totale de mémoire à 4Gi
- La limite totale de mémoire à 8Gi

---

## Commandes utiles :

### Création

1. Appliquer les namespaces :

```bash
kubectl apply -f namespaces/team-a.yaml
kubectl apply -f namespaces/team-b.yaml
kubectl apply -f namespaces/team-c.yaml
```

2. Créer les quotas :

```bash
kubectl apply -f resource-quota/quota-team-a.yaml
kubectl apply -f resource-quota/quota-team-b.yaml
kubectl apply -f resource-quota/quota-team-c.yaml
```

### Vérification

1. Lister les namespaces:

```bash
kubectl get namespaces
```

2. Inspecter les quotas définis pour chaque équipe :

```bash
kubectl get resourcequota -n team-a
kubectl get resourcequota -n team-b
kubectl get resourcequota -n team-c
```

3. Regarder si un dépassement de quota empêche la création d'un pod :

```bash
kubectl get events -n dev
```

### Nettoyage

```bash
kubectl delete namespaces team-a
kubectl delete namespaces team-b
kubectl delete namespaces team-c
```

La suppression d'un namespace entraîne la suppression de toutes les ressources qu'il contient.
