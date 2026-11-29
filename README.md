@echo off
title PC Virtual - EnzinOS
color 0A
cls

:login
echo ========================================
echo          LOGIN DO PC VIRTUAL
echo ========================================
set /p user=Usuario: 
set /p pass=Senha: 

if "%user%"=="Enzin" if "%pass%"=="Enzo12" goto desktop
echo.
echo [!] Usuario ou senha incorretos. Tente novamente.
echo.
pause
cls
goto login

:desktop
cls
echo ========================================
echo          BEM-VINDO AO ENZINOS
echo ========================================
echo.
echo [1] Abrir Bloco de Notas
echo [2] Informacoes do Sistema
echo [3] Calculadora
echo [4] Desligar PC Virtual
echo.
set /p opcao=Escolha uma opcao: 

if "%opcao%"=="1" goto notepad
if "%opcao%"=="2" goto sysinfo
if "%opcao%"=="3" goto calc
if "%opcao%"=="4" goto exit
goto desktop

:notepad
cls
echo === Bloco de Notas ===
echo Digite seu texto (pressione Ctrl+C para sair):
pause >nul
goto desktop

:sysinfo
cls
echo === Informacoes do Sistema ===
echo Sistema: EnzinOS v1.0
echo Usuario Atual: Enzin
echo Status: Conectado
echo.
pause
goto desktop

:calc
cls
echo === Calculadora Simples ===
set /p calc="Digite a expressao (ex: 5+5): "
set /a resultado=%calc%
echo O resultado e: %resultado%
pause
goto desktop

:exit
cls
echo Desligando o PC Virtual...
timeout /t 3 >nul
exit
