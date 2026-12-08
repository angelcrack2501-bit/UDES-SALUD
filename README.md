# UDES Salud

App web instalable y app Android con la información básica de salud del paciente: alergias, procedimientos crónicos, medicamentos y contactos de emergencia. Proyecto académico de la Universidad de Santander (UDES).

**Demo:** https://angelcrack2501-bit.github.io/UDES-SALUD/ · **APK:** pestaña [Releases](../../releases)

## Qué hace

- Registro e inicio de sesión con validación de contraseña.
- Perfil médico con listas editables (alergias, procedimientos, medicamentos).
- Contactos de emergencia (mínimo tres).
- Funciona sin conexión e instalable en la pantalla de inicio (PWA).

## Cómo está hecho

- Una sola página (`index.html`) en HTML, CSS y JavaScript, sin dependencias.
- Datos guardados en el dispositivo (`localStorage`). Nada se envía a un servidor.
- Contraseñas protegidas con **PBKDF2-SHA256** y sal aleatoria por usuario (Web Crypto API); nunca se guardan en texto plano. Las cuentas antiguas se migran solas al iniciar sesión.
- App Android con **Capacitor 6** (`app-android/`).
- **CI:** cada cambio en `index.html` compila el APK en GitHub Actions y lo publica en Releases.

## Ejecutarlo

```bash
python -m http.server 8000   # abrir http://localhost:8000
```

La protección de contraseñas usa Web Crypto, que el navegador solo habilita en `https` o `localhost`; por eso se sirve con un servidor local y no abriendo el archivo directo. Para compilar el APK a mano, ver [`app-android/LEEME.md`](app-android/LEEME.md).

## Límites

Es un prototipo académico: los datos viven en un solo dispositivo y no hay copia en la nube ni recuperación de contraseña. Para uso clínico real haría falta un backend con autenticación, cifrado en reposo y cumplimiento de la Ley 1581 de 2012.

## Autor

Angel Vargas · Bucaramanga, Colombia · [github.com/angelcrack2501-bit](https://github.com/angelcrack2501-bit)
