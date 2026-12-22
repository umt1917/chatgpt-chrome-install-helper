# Помощник установки ChatGPT для Chrome

**Языки:** [English](README.md) | [Русский](README_RU.md) | [Deutsch](README_DE.md) | [Español](README_ES.md) | [Français](README_FR.md) | [简体中文](README_ZH.md)

Простой помощник для Windows, который может помочь установить официальное расширение ChatGPT в Google Chrome, если обычный способ установки не работает.

## Как это работает

Помощник использует запись в реестре Windows, чтобы зарегистрировать официальное расширение ChatGPT для Chrome с помощью механизма внешней установки расширений Chrome.

Включённый файл `.reg` добавляет строковый параметр `update_url` со значением `https://clients2.google.com/service/update2/crx` в раздел:

`HKEY_CURRENT_USER\Software\Google\Chrome\Extensions\hehggadaopoacecdllhhajmbjkdcmajg`

Файл не содержит изменённого или переупакованного расширения.

## Требования

- Windows
- Google Chrome
- Подключение к интернету

## Проверено на

- Операционная система: Windows 11
- Браузер: Google Chrome
- Результат: Успешно установлено и проверено автором проекта.

## Установка

1. [Скачайте последнюю ZIP-версию архива](https://github.com/umt1917/chatgpt-chrome-install-helper/releases/latest/download/ChatGPT_Chrome_install_helper.zip).
2. Распакуйте архив.
3. Проверьте файл `.reg` перед запуском.
4. Запустите файл реестра и подтвердите запрос Windows.
5. При необходимости перезапустите Google Chrome.
6. Проверьте, появилось ли официальное расширение ChatGPT в Chrome.

Установка может выполняться по-разному в зависимости от политик Chrome и Windows.

## Безопасность

- Файл реестра добавляет строковый параметр `update_url` (`https://clients2.google.com/service/update2/crx`) в раздел:
  `HKEY_CURRENT_USER\Software\Google\Chrome\Extensions\hehggadaopoacecdllhhajmbjkdcmajg`
- Всегда проверяйте файл `.reg` перед запуском.
- Расширение загружается через механизм обновления расширений Google.
- Никогда не запускайте изменённые файлы из ненадёжных источников.
- Дополнительные рекомендации по безопасному использованию см. в [SECURITY.md](SECURITY.md).

## Отказ от ответственности

Это неофициальный проект сообщества. Он не связан с OpenAI или Google, не одобрен и не поддерживается этими компаниями.

Используйте его на свой страх и риск. Автор не несёт ответственности за проблемы, вызванные изменением реестра Windows.

## Лицензия

Лицензия MIT. См. [LICENSE](LICENSE).
