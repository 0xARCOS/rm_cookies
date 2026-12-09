# rm_cookies

Script en Bash que abre una página HTML en una ventana privada de Firefox para borrar cookies con JavaScript y
cierra el navegador unos segundos después.

![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Firefox](https://img.shields.io/badge/Firefox-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white)

## Cómo funciona

1. `borrar_cookies.sh` localiza su propio directorio y abre `borrar_cookies.html` con
   `firefox --private-window`.
2. Al cargar, la página recorre `document.cookie`, caduca cada cookie (fecha de expiración en 1970, `path=/`),
   muestra "Cookies borradas con éxito" e intenta cerrar la ventana a los 2 segundos.
3. El script espera 3 segundos y cierra Firefox con `pkill -f "firefox"`.
4. El inicio y el final de cada ejecución se registran con fecha en `borrar_cookies.log`, junto al script.

## Estructura

```
rm_cookies/
├── borrar_cookies.sh     # lanza Firefox, espera y lo cierra; escribe el log
├── borrar_cookies.html   # página que borra las cookies accesibles con JavaScript
└── README.md
```

## Requisitos

- Bash (Linux, macOS, o WSL / Git Bash en Windows)
- Firefox accesible como `firefox` en el `PATH`
- `pkill` (paquete `procps` en Linux; incluido en macOS)

Instalación de Firefox, si hace falta:

```bash
# Ubuntu / Debian
sudo apt update && sudo apt install firefox
# macOS (Homebrew)
brew install --cask firefox
```

## Uso

```bash
git clone https://github.com/0xARCOS/rm_cookies.git
cd rm_cookies
chmod +x borrar_cookies.sh
./borrar_cookies.sh
```

`borrar_cookies.html` debe estar en la misma carpeta que el script.

## Limitaciones y avisos

- **Cierra todas las ventanas de Firefox**: `pkill -f "firefox"` termina cualquier proceso de Firefox abierto, no
  solo la ventana privada. Guarda tu trabajo antes de ejecutarlo.
- JavaScript solo puede ver las cookies del origen de la página (aquí, un archivo local `file://`) y no las
  marcadas como `HttpOnly`. No borra las cookies de otros sitios guardadas en el perfil del navegador.
- Las ventanas privadas de Firefox ya descartan sus cookies al cerrarse.

## Contribuciones

1. Haz un fork del repositorio.
2. Crea una rama (`git checkout -b feature/nueva-funcionalidad`).
3. Haz commit de tus cambios (`git commit -m 'Añadir nueva funcionalidad'`).
4. Sube la rama (`git push origin feature/nueva-funcionalidad`).
5. Abre un Pull Request.

## Autor

Ariel Arcos — [@0xARCOS](https://github.com/0xARCOS)
