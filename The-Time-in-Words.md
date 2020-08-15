Welcome to the TiempoIngles wiki!

utilitario que permite convertir numero de hora y minutos a palabras en ingles


aplicación realizada en java,  tipo web con framework PrimeFaces servidor web para desplegar aplicacion corresponde a wildfly

Se realiza validación o restricciones
<p:inputNumber id="input" value="#{generarReporteTimeBean.hora}" minValue="1" maxValue="11" decimalPlaces="0"/>
<p:inputNumber id="input2" value="#{generarReporteTimeBean.minuto}" minValue="0" maxValue="59" decimalPlaces="0"/>

Pasos para instalar aplicativo web

En  servidor web wildfly importar el proyecto war  ( reporte_p1.war  )
Iniciar servicio wildfly
D:\wildfly-10.1.0.Final\bin>standalone.bat
Java: Jdk 1.8

Copiar war en la siguiente ruta D:\wildfly-10.1.0.Final\standalone\deployments


Ruta para iniciar la aplicación
http://localhost:8080/reporte_p1/pages/GenerarTimeWords.jsf

