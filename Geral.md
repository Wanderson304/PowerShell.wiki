**Geral**

**Tópicos não organizados**

[Como mostrar a barra de progresso no PowerShell com Write-Progress?](https://www.sharepointdiary.com/2021/11/progress-bar-in-powershell.html) <br>
[Executar conjunto de teclas sem usar o teclado](https://chatgpt.com/share/6997f883-e474-8001-8a07-69841063c64c) <br>

Simular Ctrl + C (forçando interrupção) <br>

function Enviar-CtrlC { <br>
    Add-Type -AssemblyName System.Windows.Forms <br>
    [System.Windows.Forms.SendKeys]::SendWait("^c") <br>
} <br>

function Forcar-Interrupcao { <br>
    throw "Interrompido pelo usuário (simulação Ctrl+C)" <br>
} <br>