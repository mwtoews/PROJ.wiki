# Build SQLite

    set SQLITE_PREFIX=D:\src\sqlite-amalgamation-3300100
    cd %SQLITE_PREFIX%
    cl sqlite3.c -link -dll -out:sqlite3.dll
    lib /out:sqlite3.lib sqlite3.obj
    cl shell.c sqlite3.c -Fesqlite3.exe

# Build PROJ

    mkdir build
    cd build
    set PROJ_PREFIX=D:\src\PROJ-bin
    cmake -G "NMake Makefiles" -DCMAKE_C_COMPILER=icl -DCMAKE_CXX_COMPILER=icl -DCMAKE_PREFIX_PATH=%SQLITE_PREFIX% -DSQLITE3_INCLUDE_DIR=%SQLITE_PREFIX% -DSQLITE3_LIBRARY=%SQLITE_PREFIX%\sqlite3.dll -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=%PROJ_PREFIX% ..
    cmake --build . --config Release