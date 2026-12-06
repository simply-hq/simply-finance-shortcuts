# Cómo registrar gastos a partir de SMS del banco en iPhone

Si tu banco te manda un SMS cuando haces una compra, puedes usar Atajos para que Simply Finance lea el importe y el comercio, y registre el gasto en la cuenta que elijas. Simply Finance es gratis y funciona sin conectar tu cuenta bancaria.

[Descargar Simply Finance en México](https://apps.apple.com/mx/app/simply-finance-budget-tracker/id6757169112?pt=128408632&ct=github_shortcuts_sms_mx&mt=8) · [Agregar el atajo oficial](https://www.icloud.com/shortcuts/befc8b3c25a1426da11161b12a4898c0)

Si pagas en efectivo o el aviso solo llega a la app de tu banco, puedes [anotar el gasto con el widget](quick-add-iphone.es.md).

## Crea la regla en Simply Finance

1. Ve a **Configuración → Administrar dinero → Transacciones automáticas** y pulsa **Agregar regla**.
2. Escribe una plantilla con las palabras que usa tu banco. Pon `{amount}` donde va el importe y `{merchant}` donde va el nombre del comercio. Deja el símbolo de pesos fuera de `{amount}`.
3. Elige la cuenta en MXN donde se hizo el cargo y guarda la regla.

Ejemplo ficticio de SMS: `Compra por $249.00 en Librería Ejemplo.`

Plantilla para ese mensaje: `Compra por ${amount} en {merchant}.`

El resultado esperado es un gasto de **$249.00 MXN** en **Librería Ejemplo**. Este ejemplo usa punto decimal. Si tu banco envía importes con coma decimal, registra los gastos manualmente por ahora para evitar importes incorrectos.

## Activa el atajo al recibir el mensaje

En iOS 27 o posterior, crea la automatización de mensaje dentro de un atajo nuevo. Agrega la acción **Analizar texto de transacción** de Simply Finance y usa la entrada del atajo como texto. [Pasos y captura en inglés](README.md#ios-27-and-later).

### iOS 26 y anteriores

1. Abre el enlace de iCloud en tu iPhone y agrega **Add transaction**.
2. En **Atajos → Automatización**, toca **+** y elige **Mensaje**. Usa una frase que sólo aparezca en alertas de compras y selecciona el remitente del banco si está disponible.
3. Elige la opción para ejecutar de inmediato y selecciona **Add transaction**.
4. Cuando llegue la primera alerta, revisa el importe y la cuenta del gasto registrado. Si no aparece, abre **Transacciones automáticas → Mensajes → Mensajes recientes**. Si ves el SMS, compara su texto con la plantilla. Si el registro está vacío, revisa el remitente y la frase en Atajos.

La automatización requiere un mensaje que llegue a la app Mensajes. Si tu banco sólo avisa dentro de su app, puedes registrar el gasto con el widget de Simply Finance.

Soy Jerico, el creador de Simply Finance. Si te atoras con algún paso, cuéntame cuál. Si compartes un ejemplo, usa datos ficticios. [Enviar sugerencias](https://simplyfinance.app/feedback) · [Consultar el registro de mensajes (en inglés)](README.md#check-the-message-log)
