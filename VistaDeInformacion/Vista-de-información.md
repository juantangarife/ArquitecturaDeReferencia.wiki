Establece lineamientos sobre los modelos de datos, estándares y formatos definidos en la arquitectura de referencia de CCP y los cuales deben ser usados por los arquitectos de solución.

## Modelo de transferencia
Especifica los estándares y/o formatos permitidos en CCP para la transferencia de información, a continuación se detalla cada uno:

<table>
    <thead>
        <tr>
            <th>Estandar / Protocolo</th>
            <th>URL</th>
            <th>Descripción</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>SOAP</td>
            <td><a target="_blank" href="https://www.w3.org/TR/2000/NOTE-SOAP-20000508/">https://www.w3.org/TR/2000/NOTE-SOAP-20000508/</a></td>
            <td>
                Protocolo para el intercambio de información en un entorno descentralizado y distribuido basado en XML
            </td>
        </tr>
        <tr>
            <td>REST</td>
            <td><a target="_blank" href="https://www.w3.org/2001/sw/wiki/REST">https://www.w3.org/2001/sw/wiki/REST</a></td>
            <td>
                REST o Transferencia de Estado Representacional usado al momento de realizar una comunicación entre cliente y servidor
            </td>
        </tr>
        <tr>
            <td>TLS 1.2</td>
            <td><a target="_blank" href="https://tools.ietf.org/html/rfc5246">https://tools.ietf.org/html/rfc5246</a></td>
            <td>
                Protocolo criptográfico que proporciona seguridad en las comunicaciones
            </td>
        </tr>
        <tr>
            <td>WSSECURITY</td>
            <td><a target="_blank" href="https://www.oasis-open.org/committees/download.php/16790/wss-v1.1-spec-os-SOAPMessageSecurity.pdf">https://www.oasis-open.org/committees/download.php/16790/wss-v1.1-spec-os-SOAPMessageSecurity.pdf</a></td>
            <td>
                Protocolo de comunicaciones que suministra un medio para aplicar seguridad a los Servicios Web
            </td>
        </tr>
        <tr>
            <td>RDBMS</td>
            <td><a target="_blank" href="https://tools.ietf.org/html/rfc1697">https://tools.ietf.org/html/rfc1697</a></td>
            <td>
                Define el sistema de gestión para las bases de datos relacionales
            </td>
        </tr>
        <tr>
            <td>MQTT</td>
            <td><a target="_blank" href="http://mqtt.org/">http://mqtt.org/</a></td>
            <td>
                Protocolo para IoT basado en publish/subscribe
            </td>
        </tr>
        <tr>
            <td>RDP</td>
            <td><a target="_blank" href="https://tools.ietf.org/html/rfc3550">https://tools.ietf.org/html/rfc3550</a></td>
            <td>
                Protocolo para realizar streaming de datos captados por sensores IoT sobre UDP
            </td>
        </tr>
        <tr>
            <td>WSDL</td>
            <td><a target="_blank" href="https://www.w3.org/TR/2001/NOTE-wsdl-20010315">https://www.w3.org/TR/2001/NOTE-wsdl-20010315</a></td>
            <td>
                Describe los servicios web y las operaciones que estos exponen
            </td>
        </tr>
    </tbody>
</table>

## Modelo de persistencia
Se permite el uso de bases de Datos SQL y NoSQL donde el arquitecto de solución tiene libertad de elegir el motor de base de datos que se ajuste a su solución propuesta respetando el modelo de capas presentado a continuación:

![Modelo de persistencia](imagenes/VistaInformacion/ModeloDePersistencia.png)

A continuación se presenta el modelo de dominio propuesto para CCP, el cual no es restrictivo, pero si es base para el arquitecto de solución.

![Modelo de dominio](imagenes/VistaInformacion/ModeloDeDominio.png)
