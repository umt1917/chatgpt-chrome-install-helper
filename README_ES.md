# Asistente de instalación de ChatGPT para Chrome

**Idiomas:** [English](README.md) | [Русский](README_RU.md) | [Deutsch](README_DE.md) | [Español](README_ES.md) | [Français](README_FR.md) | [简体中文](README_ZH.md)

Un sencillo asistente para Windows que puede ayudar a instalar la extensión oficial de ChatGPT en Google Chrome cuando el proceso de instalación habitual no funciona.

## Cómo funciona

El asistente utiliza una entrada del Registro de Windows para registrar la extensión oficial de ChatGPT para Chrome mediante el mecanismo de instalación externa de extensiones de Chrome.

El archivo `.reg` incluido añade el valor de cadena `update_url` con el valor `https://clients2.google.com/service/update2/crx` en:

`HKEY_CURRENT_USER\Software\Google\Chrome\Extensions\hehggadaopoacecdllhhajmbjkdcmajg`

No contiene una extensión modificada ni reempaquetada.

## Requisitos

- Windows
- Google Chrome
- Conexión a Internet

## Probado en

- Sistema operativo: Windows 11
- Navegador: Google Chrome
- Resultado: Instalado y probado correctamente por el autor del proyecto.

## Instalación

1. [Descarga el archivo ZIP más reciente](https://github.com/umt1917/chatgpt-chrome-install-helper/releases/latest/download/ChatGPT_Chrome_install_helper.zip).
2. Extrae el archivo.
3. Revisa el archivo `.reg` antes de ejecutarlo.
4. Ejecuta el archivo del Registro y acepta el aviso de confirmación de Windows.
5. Reinicia Google Chrome si es necesario.
6. Comprueba si la extensión oficial de ChatGPT aparece en Chrome.

El comportamiento de la instalación puede variar según las políticas de Chrome y Windows.

## Seguridad

- El archivo del Registro añade el valor de cadena `update_url` (`https://clients2.google.com/service/update2/crx`) en:
  `HKEY_CURRENT_USER\Software\Google\Chrome\Extensions\hehggadaopoacecdllhhajmbjkdcmajg`
- Inspecciona siempre el archivo `.reg` antes de ejecutarlo.
- La extensión se obtiene mediante el mecanismo de actualización de extensiones de Google.
- Nunca ejecutes archivos modificados procedentes de fuentes no confiables.
- Consulta [SECURITY.md](SECURITY.md) para obtener más indicaciones sobre el uso seguro.

## Aviso legal

Este es un proyecto comunitario no oficial. No está afiliado a OpenAI ni a Google, ni cuenta con el respaldo o el apoyo de estas empresas.

Úsalo bajo tu propia responsabilidad. El autor no se hace responsable de los problemas causados por modificar el Registro de Windows.

## Licencia

Licencia MIT. Consulta [LICENSE](LICENSE).
