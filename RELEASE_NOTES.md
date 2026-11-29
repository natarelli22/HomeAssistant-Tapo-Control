## O que mudou nesta versão (`2026.11.291535`)

* **Sincronização com o Upstream `v7.3.13` (`const.py`, `manifest.json`):**
  * Atualizada a dependência `pytapo==3.4.43` (`PYTAPO_REQUIRED_VERSION = "3.4.43"`), incorporando a correção de *dropouts* na reprodução de áudio e TTS pelo alto-falante da câmera (`Issue #1524`).
  * Adicionado `"pytapo.media_stream.talk"` à lista `"loggers"` do manifesto para capturar diagnósticos de timing do alto-falante no log de depuração.
* **Migração automática de diretório de gravações (`config_flow.py`):**
  * Reconectada a validação de conflitos/sobreposição de diretório de armazenamento frio e a gravação de `MEDIA_SYNC_PREVIOUS_STORAGE_PATH` em `async_step_media_sd()` e `async_step_media_tapo_care()` por meio do helper `_async_prepare_cold_storage_change()`, garantindo que `moveMediaStorage()` mova automaticamente `videos/` e `thumbs/` ao alterar o diretório pela UI.
