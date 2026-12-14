# Configuración de puntos de acceso independientes (Experimental)

[Read in English](Independent-AP-Configuration)

Disponible en MiWiFi XiaoHack Edition **v3.13.9**.

> [!WARNING]
> Funcionalidad experimental y desactivada por defecto. Utilízala únicamente con AP independientes cableados y verificados expresamente. No la actives en Xiaomi Mesh nativo ni en grupos mixtos de Mesh nativo y AP independientes. Antes de probarla, crea una copia completa de Home Assistant, incluido el almacenamiento persistente. Si la presencia controla automatizaciones críticas, prueba primero en una instancia aislada.

## 1. Escenario compatible

El piloto físico utilizó un BE7000 como principal y dos AP independientes Mi Router 3 y Mi Router 4 conectados por Ethernet, sin formar parte del Mesh nativo Xiaomi. El objetivo es conservar la identidad registrada de los trackers mientras se muestra por separado el router observado, recuperar trackers no disponibles y reducir observaciones contradictorias. Otros modelos y topologías no quedan automáticamente validados.

Antes de continuar, verifica la topología física, confirma que `parent` vacío en el censo del principal significa que el cliente está asociado al principal e identifica la MAC exacta de `parent` de cada AP. Configura una entrada MiWiFi por router participante y habilita el seguimiento de dispositivos. Conserva los ajustes de autenticación, protocolo y escaneo que ya funcionan. En una instalación compatible no es necesario habilitar SSH, cambiar firmware ni modificar la configuración física de los routers.

## 2. Configurar el router principal

En Home Assistant, abre **Ajustes → Dispositivos y servicios → MiWiFi → Configurar → Ajustes de este dispositivo** en la entrada del principal.

| Opción | Valor |
|---|---|
| Rastrear dispositivos | Activado |
| Router principal para la contención del AP independiente | Disabled (desactivado) |
| Confirmar que es un AP independiente (no Mesh nativo) | Desactivado |
| MAC del AP en el campo parent del principal | Vacío |
| Confirmar que parent vacío significa este principal | Activado, solo tras verificarlo |
| Confirmar que este grupo no contiene nodos Mesh nativos | Activado, solo tras verificarlo |

Conserva el modo AP ordinario y los demás ajustes del principal. Guarda los cambios.

## 3. Configurar cada AP independiente

Abre **Ajustes de este dispositivo** en la entrada de cada AP.

| Opción | Valor |
|---|---|
| Rastrear dispositivos | Activado |
| Punto de acceso / nodo mesh (omitir endpoints WAN y de puerta de enlace) | Activado |
| Router principal para la contención del AP independiente | Seleccionar la entrada del principal correcto |
| Confirmar que es un AP independiente (no Mesh nativo) | Activado |
| MAC del AP en el campo parent del principal | Alias MAC exacto verificado, exclusivo de este AP |
| Confirmar que parent vacío significa este principal | Desactivado |
| Confirmar que este grupo no contiene nodos Mesh nativos | Desactivado |

Guarda y repite para cada AP participante. El piloto R3/R4 no requirió la carga forzada de dispositivos; no la actives solo por habilitar la contención. Configura el grupo completo de AP independientes verificados: una topología parcial o contradictoria puede impedir la activación.

## 4. Verificar el alias MAC de parent

El alias es la MAC que devuelve realmente el router principal en el campo `parent` de sus clientes. No tiene por qué coincidir con la etiqueta del AP, su MAC en la integración o el BSSID Wi-Fi. Debe tener formato `XX:XX:XX:XX:XX:XX` y ser diferente para cada AP del grupo.

Utiliza la [guía de captura Mesh](Mesh-support-capture) y la [guía comunitaria de API de routers](Router-API-community-es) para obtener evidencias de solo lectura. Compara un cliente cuya asociación esté confirmada de forma independiente (por ejemplo, mediante su BSSID actual) con la respuesta `misystem/devicelist` o `misystem/device_list` del principal. Comprueba clientes en cada AP y en el principal, verificando el valor `parent` correspondiente y el significado de `parent` vacío. Aparecer en la lista de radio de un AP no demuestra por sí solo la asociación, porque esa lista puede contener datos antiguos. No utilices MAC pseudonimizadas de diagnósticos exportados como alias de configuración. Si no puedes verificar el alias o la topología, deja la función desactivada y solicita ayuda.

## 5. Comprobar el funcionamiento

Tras guardar todas las entradas, espera varios ciclos completos de actualización. Comprueba que las entradas cargan, los clientes conservan sus identificadores originales, los conectados aparecen como `home`, los desconectados pasan a `not_home` tras el margen de presencia configurado y el roaming no crea duplicados. Contrasta el router observado con la asociación real de un cliente. Mantén la permanencia mínima en línea al menos igual al intervalo de escaneo más el tiempo de espera de solicitudes, con margen adicional si las consultas son lentas.

Atributos relevantes del tracker:

| Atributo | Significado |
|---|---|
| `observed_router_mac` | MAC del router observado |
| `observed_entry_id` | Entrada de integración observada |
| `association_confirmed` | Si existe evidencia reciente y aceptada de la asociación |
| `signal` | Medición de señal disponible |
| `signal_source` | Fuente de la medición |
| `first_seen` | Fecha de primera detección registrada |

Una asociación no confirmada no significa automáticamente que el cliente esté desconectado. La relación registrada del dispositivo puede mantenerse estable aunque cambie el router observado. No interpretes la falta de señal como prueba de ausencia. No dependas de automatizaciones de presencia hasta verificar la instalación.

## 6. Limitaciones conocidas

- La señal del Mi Router 4 puede ser intermitente; no se interpretan como porcentajes los valores brutos superiores a 100 de su API de calidad.
- Algunos contadores de AP antiguos pueden ser incorrectos o no estar disponibles.
- `first_seen` puede reiniciarse al arrancar Home Assistant por un defecto preexistente de persistencia.
- Los alias duplicados, grupos contradictorios y topologías incompatibles impiden la contención. Antes de disponer de la topología, la función depende de que las confirmaciones manuales del usuario sean correctas.
- La validación física del Mesh nativo inalámbrico y la reversión física de este candidato siguen pendientes.

## 7. Desactivar o recuperar

Si la presencia no es fiable, deja de depender de las automatizaciones afectadas. Desactiva la confirmación de AP independiente en cada AP, selecciona Disabled en el selector del principal, borra el alias y después desactiva las dos confirmaciones experimentales del principal. Guarda todas las entradas y comprueba el funcionamiento normal. No elimines dispositivos registrados ni entradas de integración como primer paso de recuperación. Restablece el modo AP ordinario anterior únicamente si lo cambiaste y necesitas volver a la configuración previa.

Si necesitas regresar a otra versión de la integración, conserva la copia completa de Home Assistant anterior a la actualización. Revertir únicamente el código puede no recuperar los datos persistentes o las relaciones del registro anteriores; restaura la copia completa si es necesario, teniendo en cuenta que también se revertirán los cambios posteriores de HA.

## 8. Soporte

- [Reportar un problema](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/issues)
- [Issue original #396](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/issues/396)
- [Implementación #406](https://github.com/JuanManuelRomeroGarcia/hass-miwifi/pull/406)
- [Guía de captura Mesh](Mesh-support-capture)

Revisa y anonimiza los diagnósticos antes de compartirlos. No publiques credenciales, tokens, identificadores privados de red ni copias completas de HA.

Agradecimiento especial a @carpshark por las pruebas exhaustivas de AP independientes en una instalación real.
