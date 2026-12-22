# Mantenimiento curso a curso — PMDM (`0489`)

1. **Android Studio y SDK:** actualizar `compileSdk` / `targetSdk` (actualmente API 35–36), Gradle Version Catalog (`libs.versions.toml`), Kotlin 2.1+, Compose BOM, Room y Media3.
2. **Motor de videojuegos:** revisar versión LTS de **Godot 4.x** y plantillas de exportación a Android (OpenJDK + Android SDK Build-Tools + keystore de depuración).
3. **Compilación y auditoría:** ejecutar `uvx zensical build --clean` antes de etiquetar una nueva versión SemVer.
