#!/bin/bash
export WINEPREFIX="$XDG_DATA_HOME/office-wine"
export WINEARCH=win64

# Primera vez: instalar Office
if [ ! -f "$WINEPREFIX/drive_c/Program Files/Microsoft Office/root/Office16/WINWORD.EXE" ]; then
    wine /app/extra/OfficeSetup.exe
fi

# Lanzar Word
wine "$WINEPREFIX/drive_c/Program Files/Microsoft Office/root/Office16/WINWORD.EXE"
