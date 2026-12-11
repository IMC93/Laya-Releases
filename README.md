# LAYA Releases

Este repositorio es **exclusivamente de distribución** de LAYA, una inteligencia artificial personal, local y modular para Home Assistant.
No contiene código fuente, documentación interna ni historial de desarrollo (el desarrollo está en un repositorio privado).

## Qué hay aquí

- **Releases `vX.Y.Z`**: paquete portable (`Laya-X.Y.Z-portable-x64.zip`), instalador (`Laya-X.Y.Z-setup-x64.exe`) y `SHA256SUMS.txt`.
- **Release `update-channels`**: manifiestos firmados que consulta LAYA para buscar actualizaciones
  (`stable.json`, `stable.json.sig`, `beta.json`, `beta.json.sig`).

## Seguridad

Cada actualización lleva su SHA-256 y un manifiesto firmado con una clave propia de LAYA; la aplicación rechaza lo que no coincida.
Nada se instala sin confirmación de la persona usuaria. No hay credenciales en la aplicación.
