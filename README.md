# Kubernetes con Ansible

Laboratorio de automatización de un clúster Kubernetes de **un solo nodo** mediante kubeadm, CRI-O y Calico. El objetivo es practicar el aprovisionamiento y la configuración de infraestructura con Ansible.

## Qué automatiza

- Prepara el nodo: deshabilita temporalmente swap, habilita el reenvío IPv4 e instala dependencias.
- Configura repositorios APT con claves GPG y `signed-by`.
- Instala CRI-O y configura cgroups de systemd.
- Instala kubeadm, kubelet y kubectl de la serie Kubernetes v1.34 e impide su actualización automática.
- Inicializa el plano de control, configura kubectl y despliega Calico.
- Permite programar cargas en el único nodo de control, para uso en laboratorio.

## Requisitos

- Ansible en el equipo de control y la colección `ansible.posix`.
- Una VM Linux basada en Debian/Ubuntu, desechable y con conexión SSH por clave, Python 3 y sudo.
- Red IPv4 activa y acceso a los repositorios y registros usados por el playbook.
- El usuario administrativo debe existir en la VM y no debe reutilizarse un nodo que aloje otras cargas.

## Uso en laboratorio

```bash
ansible-galaxy collection install ansible.posix
cp inventory.yml inventory.local.yml
# Edita inventory.local.yml con la IP y el usuario de una única VM (grupo masters).
ansible-inventory -i inventory.local.yml --graph
ansible -i inventory.local.yml masters -m ping
ansible-playbook -i inventory.local.yml deploy.yml --syntax-check
ansible-playbook -i inventory.local.yml deploy.yml --ask-become-pass
```

Por defecto el endpoint usa la IP de la interfaz de red predeterminada. Se puede seleccionar el hostname mediante `control_plane_endpoint_mode: hostname` si es resoluble. El usuario SSH recibe el kubeconfig administrativo por defecto; `kube_admin_user` permite seleccionar otro usuario local. Dicho archivo concede acceso administrativo al clúster y debe mantenerse privado.

El CIDR de pods predeterminado es `192.168.0.0/16`: asegúrate de que no se solape con la red de la VM y revisa también los recursos de Calico. El playbook cambia la configuración de red, swap, paquetes y servicios del nodo. Haz una instantánea antes de utilizarlo.

## Comprobar el resultado

En la máquina de destino, con el usuario administrativo:

```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl get events -A
```

## Estructura

- `deploy.yml`: playbook de aprovisionamiento.
- `inventory.yml`: inventario de ejemplo sin datos reales.
- `.gitignore`: excluye inventarios locales y archivos sensibles.

No publiques contraseñas, kubeconfigs ni claves privadas en Git. La conexión SSH y sudo se gestionan fuera del inventario de ejemplo.

## Alcance y limitaciones

Es un laboratorio experimental, no una instalación de producción ni de alta disponibilidad. No se implementa todavía la incorporación de workers. CRI-O usa un repositorio prerelease y Calico recupera su última versión disponible; conviene fijar y comprobar versiones compatibles para lograr ejecuciones reproducibles. La reinstalación completa no es idempotente y puede requerir una VM nueva. No se afirma disponer de pruebas automatizadas de integración.
