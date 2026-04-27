# 🏥 HUT - HU Tool

> **A central definitiva de suporte e diagnóstico remoto para operações de TI em ambientes de missão crítica.**
> 
> <img width="371" height="491" alt="image" src="https://github.com/user-attachments/assets/6ef6ada6-a4ff-4926-a660-e91eb67c0581" />


O **HUT** é uma plataforma desenvolvida para otimizar o tempo de resposta das equipes de Nível 1 e Nível 2 (N1/N2). Ele unifica o monitoramento de rede, acesso remoto silencioso e execução de scripts de manutenção em uma interface única e fluida. O grande diferencial é a atuação **"Zero-Touch"**: o técnico consegue diagnosticar hardware, liberar disco e até acessar a tela do usuário final sem interromper a sessão ativa.

---

## 🚀 Principais Funcionalidades

* 🟢 **Smart Ping & Resolução Reversa:** Monitoramento assíncrono em tempo real. Digite o IP e o HUT resolve automaticamente o Hostname (e vice-versa), indicando visualmente o status da máquina.
* 👻 **RDP Shadowing Nativo:** Conecte-se à sessão do usuário para colaboração (com ou sem controle de mouse) de forma transparente, sem derrubar a conexão atual.
* 🧹 **Limpeza Silenciosa (Background):** Integração com o utilitário `Delprof2` para remoção de perfis de usuário antigos, liberando espaço em disco instantaneamente, sem abrir pop-ups na tela do destino.
* 💽 **Diagnóstico Oculto:** Execução do `DiskPart` e `SystemInfo` remotos via PsExec para coletar métricas de saúde e armazenamento da máquina alvo.
* 🎨 **UI/UX Customizável:** Interface fluida com suporte nativo a bordas arredondadas (Windows 11 API) e paleta de cores 100% personalizável para adequação visual.

---

## ⚙️ Arquitetura e Requisitos Críticos

O HUT foi desenhado para rodar sem a necessidade de instalar "agentes" pesados nas máquinas cliente. No entanto, ele depende da presença de ferramentas administrativas nativas em caminhos específicos do sistema.

### 💻 Na Máquina do Técnico (Mesa de Controle)
* **SO:** Windows 10/11 (Privilégios Administrativos na rede).
* **Ambiente:** [.NET Desktop Runtime 6.0](https://dotnet.microsoft.com/download/dotnet/6.0) ou superior.
* **Motor PsExec:** O binário `PsExec.exe` deve estar obrigatoriamente em:
    `C:\Windows\System32\PsExec.exe`
* **VNC Viewer:** Para fallback de acesso remoto, instalado em:
    `C:\Program Files\uvnc bvba\UltraVNC\vncviewer.exe`

### 🖥️ Nas Máquinas Alvo (Destino)
* **Limpador de Perfis:** O executável `delprof2.exe` deve estar no PATH do sistema:
    `C:\Windows\System32\delprof2.exe`
* **Rede:** O Firewall deve permitir tráfego SMB/RPC (Portas TCP 135 e 445) e RDP (Porta 3389).

---

## 🛠️ Stack Tecnológico

* **Linguagem:** VB.NET (Visual Studio)
* **Framework:** .NET 6 / Windows Forms
* **Integrações de SO:** Chamadas de baixo nível (`dwmapi.dll`, `Gdi32.dll`), WMI/CIM e automação de CMD/PowerShell.

---

**© 2026 - Desenvolvido por Rodrigo Teixeira Fernandes.** *Ferramenta arquitetada para ganho de produtividade corporativa e redução de MTTR.*
