# Proceso de despliegue

1. Definir versionCode y versionName en `app/build.gradle.kts`.
2. Crear el keystore (.jks) y guardarlo fuera del repositorio.
3. Build > Generate Signed App Bundle / APK, elegir release.
4. Probar el paquete generado en `app/release`.
5. Crear la app en Google Play Console y completar la ficha.
6. Subir el AAB a prueba interna, luego cerrada y después producción.
7. Subir los cambios a GitHub y crear un tag por versión.

Comandos Git:

    git add .
    git commit -m "Agrega README y documentación técnica"
    git push
