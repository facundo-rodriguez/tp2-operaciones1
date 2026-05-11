# TP02 - Gestión de usuarios y permisos en Linux

Configuración de un usuario de sistema con permisos granulares para deploy automatizado.

## Escenario
Usuario 'devops-deploy' que puede ejecutar scripts y escribir logs, pero **no puede modificar archivos de configuración** ni usar sudo.

## Modelo de permisos aplicado
| Recurso | Propietario | Grupo | Permisos | devops-deploy puede |
|---|---|---|---|---|
| /opt/deploy-app/scripts | devops-deploy | deploy-team | 750 | leer + ejecutar |
| /opt/deploy-app/logs | devops-deploy | deploy-team | 770 | leer + escribir |
| /opt/deploy-app/config | root | deploy-team | 750 | solo leer |

## Uso
Para verificar el estado de los permisos, ejecutar el script de auditoría:
```bash
bash scripts/verificar-permisos.sh