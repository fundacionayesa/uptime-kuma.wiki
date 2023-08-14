##  Creación del rol de reinicio
Para el uso de la notificación de reinicio de AWS es necesario generar en la cuenta de AWS un rol al que se conectará el servicio de uptime kuma, así como una política de permisos.

### Creación de la política
1. En la página de AWS, acceder a "Identity and Access Management (IAM)". Una vez ahí, vamos a la sección de "Políticas".
2. Le damos a "Crear política".
3. Seleccionamos (o buscamos si no aparece) el servicio "EC2"
4. En "acciones permitido", fitramos por "Reboot" y nos saldrá una única opción "RebootInstances", la marcamos.
5. En "Recursos", marcamos "Especifico", le damos a "Agregar ARN".
6. Seleccionamos "Esta cuenta", "cualquier region" y en "resource instance" ponemos el ID de la instancia que queremos reiniciar. Pulsamos "Agregar ARN".
7. Repetimos el 6 añadiendo mas ARN si tuviesemos mas maquinas que reiniciar.
8. Pulsamos siguiente, le damos un nombre de a la pólitica, y pulsamos en "Crear Política".

### Creación del rol

1. En la página de AWS, acceder a "Identity and Access Management (IAM)". Una vez ahí, vamos a la sección de roles.
2. Creamos un nuevo rol. En "Tipo de entidad de confianza" seleccionamos "Política de confianza personalizada".
3. Escribir el siguiente texto cambiando los placeholders necesarios:

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::PLACEHOLDER_AWS_CLIENT_ID:role/PLACEHOLDER_AWS_ROLE_NAME"
            },
            "Action": "sts:AssumeRole",
            "Condition": {
                "StringEquals": {
                    "sts:ExternalId": "PLACEHOLDER_EXTERNAL_ID"
                }
            }
        }
    ]
}
```

4. Pulsamos siguiente para ir al paso de permisos.
5. Marcamos la política que hemos creado anteriormente y pulsamos en "Siguiente"
6. Asignamos un nombre al rol y pulsamos en crear.
7. Una vez creado, si accedemos al detalle del rol podremos copiar el ARN que tenemos que introducir en los tags de UPTIME KUMA