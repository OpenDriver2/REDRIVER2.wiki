## Перед установкой
Вам нужна копия двух дисков Driver 2, чтобы запустить и играть в REDRIVER2.

По юридическим соображениям проект не предоставляет содержимое дисков Driver 2 и вам нужно получить его **самостоятельно**

## Информация о версиях игр
Имеется как минимум две версии игры, и они отличаются между собой, см. [Game-version-differences](https://github.com/OpenDriver2/REDRIVER2/wiki/Game-version-differences).

Больше информации о дисках здесь: http://redump.org/discs/quicksearch/driver-2/

Поддерживаемые версии:
|Сериийный номер|Регион/Язык|Описание|Дата компиляции PS-EXE|Статус|
|---|---|---|---|---|
|SLES-02993 / SLES-12993| PAL EU/English | **Initial** rev 1.0 | Oct 12 2000 |Полная поддержка
|SLES-02993-P / SLES-12993-P| PAL EU/English | **Platinum** rev 1.1 | Oct 29 2000 |Полная поддержка
|SLUS-01161 / SLUS-01318| NTSC US/English | **Initial** rev 1.0| Oct 12 2000 |Полная поддержка
|SLUS-01161GH / SLUS-01318GH| NTSC US/English |**Greatest Hits** rev 1.1| Oct 29 2000 |Полная поддержка

## Установка (новый способ)
- Если у вас диски - снимите образы двух дисков **Driver 2** в формат ISO или BIN/CUE file (используя программу CDMage или UltraISO)
- Скачайте [последнюю версию REDRIVER2](https://github.com/OpenDriver2/REDRIVER2/releases) или [ночную сборку](https://ci.appveyor.com/project/SoapyMan/redriver2-10jm8/branch/master) и извлеките её в **<ВАША_ПАПКА_С_ИГРОЙ>**
- Переместите образы первого и второго диска в папку **<ВАША_ПАПКА_С_ИГРОЙ>**/install переименуйте их как **Driver2CD1.bin** и **Driver2CD2.bin** соответственно
- Убедитесь что в **config.ini** в секции `[cdfs]` параметр image указывает на образ диска 1 (пример: `image=install/Driver2CD1.bin`)
- Установите последнюю версию Java
- Запустите **_convert_cd_fmv_xa.bat** и дождитесь окончания
- Запустите REDRIVER2

## Старый способ установки (Windows)
- Если у вас диски - снимите образы двух дисков **Driver 2** в формат ISO или BIN/CUE file (используя программу CDMage или UltraISO)
- Распакуйте образ ISO или BIN/CUE первого диска в папку с игрой (далее как **<ВАША_ПАПКА_С_ИГРОЙ>**) на жёсткий диск (пример: **"D:\Games\Driver 2\"**) [(пример на картинке)](https://i.ibb.co/jVXCc0C/extract.png)
- Если ваша версия игры - **PAL**, переименуйте файл `DRIVER2/GFX/SPLASH1P.TIM` в `DRIVER2/GFX/SPLASH1N.TIM` (сменить **P** to **N**)

- (Необязательно) go to **<ВАША_ПАПКА_С_ИГРОЙ>\DRIVER2\FMV** и удалите все файлы с расширением .STR (чтобы остались только .SBN). Так же удалите все файлы из папки **<ВАША_ПАПКА_С_ИГРОЙ>\DRIVER2\XA**

- Скачайте [последнюю версию REDRIVER2](https://github.com/OpenDriver2/REDRIVER2/releases) или [ночную сборку](https://ci.appveyor.com/project/SoapyMan/redriver2-10jm8/branch/master) и извлеките её в **<ВАША_ПАПКА_С_ИГРОЙ>** [(пример)](https://i.ibb.co/YpdFLGH/replace.png) [(result)](https://i.ibb.co/ZKwsVfh/result.png)

## Установка (Linux)
Шаги примерно похожи на те, что для Window кроме путей файлов. Но вам необходимо установить пакеты для платформы **i386** если у вас **amd64**:
- `libsdl2-2.0-0:i386`
- `libopenal:i386`
- `libjpeg-turbo8:i386`

## Конвертирование видео и аудио
0. Скачайте [jPSXdec](https://github.com/m35/jpsxdec/releases) и установите последнюю Java (если необходимо)
1. Запустите jPSXdec, откройте ISO или BIN/CUE file образ первого диска
2. Смените папку в поле **Directory** на **<ВАША_ПАПКА_С_ИГРОЙ>**
3. Внизу в окне jPSXdec раскройте выпадающее меню и выберите **All videos**, затем нажмите **Select...**
4. Снова раскройте это выпадающее меню и выберите **All audio (excluding video audio)**, нажмите **Select...** [(пример)](https://i.ibb.co/wwD01fQ/jpsxproc.png)
5. Нажмите **Save All Selected** и проверьте, чтобы в списках были AVI и WAV файлы, затем нажмите **Start** [(пример)](https://i.ibb.co/PxpzYyy/jpsxproc2.png)
6. Повторите шаги 1-5 для второго диска.

# После всех действий с дисками
Вам так же понадобится установить MSVC++ Redist 2016-2019:
https://aka.ms/vs/16/release/vc_redist.x86.exe

После, в **<ВАША_ПАПКА_С_ИГРОЙ>** запустите **REDRIVER2.exe** (красный значок RED2). Если вы выполнили действия по установке некорректно, то выйдет сообщение об ошибке.

Не забудьте посмотреть [управление](https://github.com/OpenDriver2/REDRIVER2/wiki/Controls) 

Наслаждайтесь игрой в улучшенную версию Driver 2 на ПК без эмуляции!