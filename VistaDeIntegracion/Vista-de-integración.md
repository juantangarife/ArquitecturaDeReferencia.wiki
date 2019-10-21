En esta sección se detallan los conectores habilitados para comunicar las zonas de servicios descritas previamente, así como los componentes de integración elegidos para habilitar las conexiones entre las zonas.

Para las comunicaciones de call and return utilizamos el bus de servicios para que los servicios expuestas se pudieran reutilizar más. En este tipo de comunicaciones habilitamos los protocolos y formatos REST/JSON y SOAP/XML.

De la misma forma, para las comunicaciones asíncronas se propone trabajar con mecanismos basados en eventos, para la cual se utilizaría un message broker donde estarían las colas de mensajes por las que se comunican los servicios. Para este tipo de conectores habilitamos los protocolos y formatos REST/JSON y SOAP/XML.

Finalmente, teniendo en cuenta los servicios de IoT descritos en el blueprint de servicios se habilitó un conector de data streaming para recibir los datos que los dispositivos capten de una manera constante. Para este tipo de comunicaciones habilitamos el protocolo MQTT/TCP y RTP/UDP.
