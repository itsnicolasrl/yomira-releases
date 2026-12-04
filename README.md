# Fuentes de Yomira

Yomira descarga de esta rama las fuentes en línea que activa cada persona. No hay nada que instalar a mano.

- `index.json`: catálogo de fuentes, con la versión, el tamaño y la huella SHA-256 de cada paquete.
- `bundles/`: un paquete `.yext` por extensión.
- `*.sig`: firma Ed25519 de cada archivo. Yomira rechaza cualquier archivo cuya firma no corresponda a la clave pública que lleva la aplicación.

Los paquetes se compilan a partir de [keiyoushi/extensions-source](https://github.com/keiyoushi/extensions-source), distribuido bajo la [licencia Apache 2.0](LICENSE), sin modificar su código. Yomira no aloja obras ni está afiliada a los sitios que consultan las fuentes.
