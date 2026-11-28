<p align="center">
  <img src="./banner.jpeg" alt="k3stool — El ecosistema TUI para k3s y Homelabs" width="100%" />
</p>

<h3 align="center">El ecosistema TUI para operar clústeres k3s y Homelabs sin accidentes.</h3>

<p align="center">
  Suite de herramientas interactivas de terminal diseñadas bajo una filosofía <strong>fail-safe</strong>, sin operadores pesados y coordinadas mediante el contrato de etiquetas <code>tsure.io/*</code>.
</p>

---

### Herramientas del ecosistema

| Herramienta | Propósito | Capa | Documentación |
| :--- | :--- | :--- | :--- |
| **`k3access`** | Gestor TUI de Namespaces, afinidad por agente y doble candado | Aislamiento k3s | [Docs](https://k3stool.github.io/k3acess/) |
| **`klared`** | Despliegue y traslado sin cortes de túneles `cloudflared` | Exposición | [Docs](https://k3stool.github.io/klared/) |
| **`kpg`** | Administración, traslados LSN y backups de PostgreSQL (CNPG) | Bases de datos | [Docs](https://k3stool.github.io/kpg/) |
| **`k3g`** | Clústeres Garage S3 con quórum, migraciones y cliente SigV4 | Almacenamiento | [Docs](https://k3stool.github.io/k3g/) |
| **`tacl`** | Control visual y jerárquico de ACLs para Headscale con escudo SSH | Red | [Docs](https://k3stool.github.io/tacl/) |

---

### Principios de diseño

* **Seguridad activa:** *Pre-flights* automáticos, doble candado en borrados, rollbacks en despliegues fallidos y protección contra bloqueos SSH.
* **Cero sobrecarga:** Binarios autocontenidos (Linux y Windows) sin operadores pesados ni CRDs innecesarios.
* **Contrato `tsure.io/*`:** Propiedad exclusiva de labels y lectura compartida de afinidad de nodos para que todas las herramientas convivan sin pisarse.
