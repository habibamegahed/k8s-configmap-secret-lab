
### Description

| File | Description |
|-----|-------------|
| `cm-env.yaml` | Pod that injects ConfigMap values using `envFrom`. |
| `cm-sel.yaml` | Pod that injects specific ConfigMap keys with custom variable names. |
| `secret-env.yaml` | Pod that injects Secret values as environment variables. |
| `cmsec.yaml` | Pod that uses both ConfigMap and Secret together. |
| `deploy-config.yaml` | Deployment with 3 replicas using ConfigMap and Secret values. |

---

## Technologies Used

- Kubernetes
- kubectl
- BusyBox container image

---

## Key Concepts

### ConfigMap
Used to store **non-sensitive configuration data** such as environment variables and application settings.

### Secret
Used to store **sensitive data** such as passwords, tokens, and credentials.

### Environment Variable Injection
Both ConfigMaps and Secrets can be injected into containers using:

- `env`
- `envFrom`
- `configMapKeyRef`
- `secretKeyRef`

---

## Example Commands

Apply resources:

```bash
kubectl apply -f <file>.yaml
