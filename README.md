# OCI ARM Stack Auto-Retry

Reintenta automáticamente cada **10 minutos** tu Stack de Oracle Cloud (`VM.Standard.A1.Flex` Always Free) usando GitHub Actions. En cuanto logra crear la instancia (`SUCCEEDED`), **el workflow se desactiva solo** para dejar de ejecutarse.

## Configuración (solo 3 Secrets)

1. En **Oracle Cloud**:
   * Toca tu ícono de perfil (arriba a la derecha) → **My profile** (o tu usuario).
   * En la pestaña **Tokens and keys** → **API keys** → **Add API key**.
   * Selecciona **Generate API key pair** → toca **Download Private Key** (archivo `.pem`) → toca **Add**.
   * Copia el texto completo de **Configuration file preview** (empieza con `[DEFAULT]`).

2. En este repositorio de **GitHub** (`Settings → Secrets and variables → Actions → New repository secret`), agrega estos **3 secrets**:
   * **`OCI_CONFIG`**: Pega el bloque completo de **Configuration file preview** (`[DEFAULT]`, `user=...`, `fingerprint=...`, `tenancy=...`, `region=...`).
   * **`OCI_PRIVATE_KEY`**: Abre el archivo `.pem` descargado como texto y pega todo su contenido (`-----BEGIN PRIVATE KEY----- ... -----END PRIVATE KEY-----`).
   * **`OCI_STACK_ID`**: Pega el OCID de tu Stack (`ocid1.ormstack.oc1...`, aunque también acepta un Job OCID `ocid1.ormjob.oc1...` y resuelve el Stack automáticamente).

3. Ve a la pestaña **Actions → OCI ARM Stack Auto-Retry → Run workflow** para probarlo al instante.
