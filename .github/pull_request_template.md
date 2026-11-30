## Qué cambia y por qué



## Cómo lo probaste



## Antes de pedir revisión

El CI ya corre las pruebas, el lint, el build, el escáner de n8n y la búsqueda de dominios retirados. Esto es lo que no revisa:

- [ ] Todo lo que se ve en n8n está en inglés: nombres, descripciones, opciones, errores y las notas de las plantillas.
- [ ] Si cambia lo que hace el nodo, hay prueba en `nodes/Allsign/*.test.ts` y lo probé en un n8n local con `npm start`.
- [ ] No agregué `dependencies` en `package.json`: n8n no verifica paquetes que las tengan.
- [ ] Las plantillas de `examples/` no traen credenciales ni datos reales.
- [ ] Si rompe workflows que ya existen, lo digo arriba para la sección de actualización del `CHANGELOG.md`.
