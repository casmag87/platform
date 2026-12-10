# PostgreSQL på Kubernetes

## 1. Formål

PostgreSQL er installeret i Minikube som en fælles databasekomponent til applikationer i Kubernetes-platformen.

Installationen administreres med Helm og anvender PersistentVolumeClaim (PVC) til permanent datalagring.

Databasen kan tilgås både:
- Internt fra Kubernetes-applikationer via Cluster DNS.
- Eksternt fra udviklingsmaskinen via NodePort og DBeaver.

## 2. Arkitektur

| Komponent | Konfiguration |
|---|---|
| Database | PostgreSQL |
| Version | 17 |
| Namespace | applications |
| Helm release | postgresql |
| Helm chart | applications/charts/postgresql |
| Service | postgresql |
| Service type | NodePort |
| Intern port | 5432 |
| Ekstern port | 30432 |
| Persistent storage | 2 Gi |
| StorageClass | standard |
| Access mode | ReadWriteOnce |

### Forbindelse internt i Kubernetes

Applikationer i Kubernetes kan forbinde til databasen via:

```text
postgresql.applications.svc.cluster.local:5432
```

### Forbindelse fra udviklingsmaskinen

```text
Host: 192.168.49.2
Port: 30432
```

## 3. Databasekonfiguration

| Parameter | Værdi |
|---|---|
| Database | appdb |
| Username | postgres |
| Password | postgres123 |

Adgangskoden er beregnet til det lokale udviklingsmiljø og må ikke genbruges i produktion.

## 4. Helm-installation

PostgreSQL er installeret med Helm:

```bash
helm upgrade --install postgresql \
  ~/platform/applications/charts/postgresql \
  --namespace applications
```

Opdater installationen efter ændringer i Helm-chartet:

```bash
helm upgrade postgresql \
  ~/platform/applications/charts/postgresql \
  --namespace applications
```

Kontrollér installationen:

```bash
helm list -n applications
```

## 5. Kubernetes-ressourcer

Se alle PostgreSQL-ressourcer:

```bash
kubectl get pods,pvc,services,secrets -n applications
```

Se pod-status:

```bash
kubectl get pods -n applications
```

Se logs:

```bash
kubectl logs -n applications deployment/postgresql
```

Se service:

```bash
kubectl get svc postgresql -n applications
```

## 6. Persistent storage

PostgreSQL bruger en PersistentVolumeClaim på 2 Gi.

PVC'en monteres i containeren på:

```text
/var/lib/postgresql/data
```

PostgreSQL anvender følgende datasti:

```text
/var/lib/postgresql/data/pgdata
```

Kontrollér PVC:

```bash
kubectl get pvc -n applications
```

PVC-status skal være:

```text
STATUS: Bound
```

### Test af persistent storage

Vi har testet, at data overlever en genstart af PostgreSQL-podden.

Testen blev udført ved at:

1. Oprette en tabel i PostgreSQL.
2. Indsætte en testværdi.
3. Slette PostgreSQL-podden.
4. Lade Kubernetes oprette en ny pod.
5. Kontrollere, at testdata stadig eksisterede.

Resultat: Bestået.

Bemærk: PVC'en indeholder databasefilerne. Hvis PVC'en slettes, kan data gå tabt. Helm-uninstall kan også slette PVC'en, fordi den er en del af Helm-releasen. Tag backup, før du fjerner installationen.

## 7. Genstart af PostgreSQL

Kubernetes sørger automatisk for at genskabe podden, hvis den slettes.

Eksempel:

```bash
kubectl delete pod \
  -n applications \
  -l app.kubernetes.io/instance=postgresql
```

Kontrollér, at en ny pod bliver oprettet:

```bash
kubectl get pods -n applications -w
```

## 8. DBeaver-forbindelse

Opret en PostgreSQL-forbindelse med følgende værdier:

```text
Host:     192.168.49.2
Port:     30432
Database: appdb
Username: postgres
Password: postgres123
```

Der kræves ikke `kubectl port-forward`, da databasen eksponeres via NodePort.

## 9. Kubernetes-netværk

Service er tilgængelig internt på:

```text
postgresql.applications.svc.cluster.local:5432
```

Eksternt via Minikube:

```text
192.168.49.2:30432
```

NodePort er valgt for at gøre databasen direkte tilgængelig fra udviklingsmaskinen.

I et produktionsmiljø bør ekstern databaseadgang begrænses og sikres efter behov.

## 10. Status

| Funktion | Status |
|---|---|
| PostgreSQL deployment | Implementeret |
| Helm chart | Implementeret |
| Kubernetes Service | Implementeret |
| NodePort | Implementeret |
| Persistent storage | Implementeret |
| DBeaver-adgang | Testet |
| Data overlever pod-genstart | Testet |
| Backup og restore | Ikke implementeret |
| Produktionssikker credentials | Ikke implementeret |

## 11. Fremtidige forbedringer

- Automatiseret backup af PostgreSQL.
- Test af restore fra backup.
- Secrets management.
- Resource monitoring med Prometheus.
- PostgreSQL metrics og Grafana-dashboard.
- Eventuel overgang fra Deployment til StatefulSet, hvis behovet opstår.
