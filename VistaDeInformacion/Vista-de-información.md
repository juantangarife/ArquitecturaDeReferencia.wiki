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
            <td><a href="https://www.w3.org/TR/2000/NOTE-SOAP-20000508/">https://www.w3.org/TR/2000/NOTE-SOAP-20000508/</a></td>
            <td>
                Protocolo para el intercambio de información en un entorno descentralizado y distribuido basado en XML
            </td>
        </tr>
        <tr>
            <td>REST</td>
            <td></td>
            <td>
                REST o Transferencia de Estado Representacional usado al momento de realizar una comunicación entre cliente y servidor
            </td>
        </tr>
        <tr>
            <td>TLS 1.2</td>
            <td></td>
            <td>
                Protocolo criptográfico que proporciona seguridad en las comunicaciones
            </td>
        </tr>
        <tr>
            <td>WSSECURITY</td>
            <td></td>
            <td>
                Protocolo de comunicaciones que suministra un medio para aplicar seguridad a los Servicios Web
            </td>
        </tr>
        <tr>
            <td>RDBMS</td>
            <td></td>
            <td>
                Define el sistema de gestión para las bases de datos relacionales
            </td>
        </tr>
        <tr>
            <td>MQTT</td>
            <td></td>
            <td>
                Protocolo para IoT basado en publish/subscribe
            </td>
        </tr>
        <tr>
            <td>RDP</td>
            <td></td>
            <td>
                Protocolo para realizar streaming de datos captados por sensores IoT sobre UDP
            </td>
        </tr>
        <tr>
            <td>WSDL</td>
            <td></td>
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
