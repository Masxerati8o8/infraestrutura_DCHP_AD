# Laboratório de Infraestrutura de Redes: Active Directory, DHCP e DNS no Windows Server - Hypervisor: Oracle VirtualBox



Este projeto consiste no planejamento, implementação, resolução de problemas e validação de uma infraestrutura de rede local corporativa virtualizada. Utilizando o **Windows Server** como Controlador de Domínio **(Active Directory)**, servidor **DHCP** e servidor **DNS**, integrando com sucesso uma máquina **Windows Cliente** ao domínio de forma 100% dinâmica.
<br>
<br>
## Objetivo com o projeto. 

O objetivo principal foi simular um ambiente de TI empresarial com gerenciamento centralizado de identidades, segurança e distribuição automatizada de configurações de rede (Consiste em um pequeno projeto, por tal motivo as maquinas não possuem acesso a rede WAN).

<br>


## Funcionamento: 

Após a instalação e ativação da função de Servidor DHCP no Windows Server (SRV-Active-Director), foi configurado um escopo direcionado para a rede local (LAN). O objetivo principal do serviço é automatizar e centralizar a distribuição de endereços IP dinâmicos, máscaras de sub-rede e diretrizes de inicialização para as estações de trabalho.

<br>

## Topologia Lógica da Rede

Toda a comunicação foi isolada dentro de uma rede virtual para garantir a segurança e simular fielmente o perímetro interno de uma organização.
<br>
<br>
## Modo de funcionamento:

Windows Server (Nome: SRV-Active-Director)

    Interface: Estática

    Endereço IP: 192.168.10.10

    Máscara de Sub-rede: 255.255.255.0

    Funções: Controlador de Domínio (DC), Servidor DNS e Servidor DHCP

Windows Cliente (Nome: Windows-Normal)

    Interface: Dinâmica (DHCP)

    Endereço IP Obtido: 192.168.10.50

    Máscara de Sub-rede: 255.255.255.0

    Função: Estação de Trabalho do Usuário


Foi implementado um escopo com o range em: 192.168.10.50 | 192.168.10.200

<br>

# Exemplo de funcionamento apenas com Windows_SRV e um Cliente (Conforme Testado):


```mermaid
graph LR
    %% Configuração de Estilos em Tons de Roxo
    classDef serverStyle fill:#2e1065,stroke:#7c3aed,stroke-width:2px,color:#fff,rx:10px,ry:10px;
    classDef clientStyle fill:#4c1d95,stroke:#a78bfa,stroke-width:2px,color:#fff,rx:10px,ry:10px;
    classDef boxStyle fill:#faf5ff,stroke:#ddd6fe,stroke-width:2px,stroke-dasharray: 5 5,color:#2e1065,font-weight:bold;

    subgraph LAB_AD ["🌐 Rede Interna: LAB_AD"]
        Server["🖥️ Windows Server <br><b>SRV-Active-Director</b><br><br>• Interface: Estática<br>• IP: 192.168.10.10<br>• Máscara: 255.255.255.0<br>• Funções: DC, DNS e DHCP"]:::serverStyle
        
        Client["💻 Windows Cliente <br><b>Windows-Normal</b><br><br>• Interface: Dinâmica (DHCP)<br>• IP Obtido: 192.168.10.50<br>• Máscara: 255.255.255.0<br>• Função: Estação de Trabalho"]:::clientStyle
        
        %% Conexões de Serviços Centrais
        Server -->|"(DHCP) Atribui IP via Escopo"| Client
        Server -->|"(DNS) Resolve labTeste.com - Opção 006"| Client
        Server -->|"(AD DS) Autentica usuário suporte.ti"| Client
    end

    style LAB_AD boxStyle
    
    %% Colorindo as linhas de conexão (Links) com Roxo Vibrante
    linkStyle 0 stroke:#7c3aed,stroke-width:2px;
    linkStyle 1 stroke:#7c3aed,stroke-width:2px;
    linkStyle 2 stroke:#7c3aed,stroke-width:2px;
```

# Exemplo de funcionamento com mais clientes: 


```mermaid
graph TD
    %% Configuração de Estilos (Roxo Corporativo e Neon)
    classDef serverStyle fill:#2e1065,stroke:#7c3aed,stroke-width:2px,color:#fff,rx:10px,ry:10px;
    classDef clientStyle fill:#4c1d95,stroke:#a78bfa,stroke-width:1.5px,color:#fff,rx:8px,ry:8px;
    classDef boxStyle fill:#faf5ff,stroke:#ddd6fe,stroke-width:2px,stroke-dasharray: 5 5,color:#2e1065,font-weight:bold;
    classDef adendoStyle fill:#2e1065,stroke:#7c3aed,stroke-width:2.5px,color:#fff,rx:12px,ry:12px;

    %% =========================================================
    %% PARTE 1: DIAGRAMA DA REDE
    %% =========================================================
    subgraph LAB_AD ["🌐 Rede Interna: LAB_AD"]
        direction LR
        Server[🖥️ Windows Server <br><b>SRV-Active-Director</b><br><br>• IP: 192.168.10.10<br>• AD DS / DHCP / DNS]:::serverStyle
        
        %% Estações de Trabalho
        Client1[💻 Windows Cliente 1<br><b>Windows-Normal</b><br>• IP: 192.168.10.50]:::clientStyle
        Client2[💻 Windows Cliente 2<br><b>VBox-Client-02</b><br>• IP: 192.168.10.51]:::clientStyle
        Client3[💻 Windows Cliente 3<br><b>VBox-Client-03</b><br>• IP: 192.168.10.52]:::clientStyle
        Client4[💻 Windows Cliente 4<br><b>VBox-Client-04</b><br>• IP: 192.168.10.53]:::clientStyle
        Client5[💻 Windows Cliente 5<br><b>VBox-Client-05</b><br>• IP: 192.168.10.54]:::clientStyle
        
        %% Conexões
        Server -->|"(AD / DHCP / DNS)"| Client1
        Server -->|"(DHCP)"| Client2
        Server -->|"(DHCP)"| Client3
        Server -->|"(DHCP)"| Client4
        Server -->|"(DHCP)"| Client5
    end

```
# Validação de Funcionamento

Nesta etapa crucial do projeto. O diretório, foi estruturada com uma Unidade Organizacional (Funcionarios > users > SuporteTi) dedicada exclusivamente ao setor de suporte. Foi realizado o provisionamento do usuário: suporte.ti, configurado com o User Principal.

Name: suporte.ti@labTeste.com. 

Essa organização lógica permitiu testar não apenas a criação de objetos, mas também a eficácia da autenticação centralizada do domínio. A prova real do sucesso operacional foi o logon utilizando o usuário do Active Directory.

    Domínio: labteste
    Usuário: suporte.ti
    Senha: @lab1234
    Status: Autenticado com sucesso.

"A mensagem 'Bem-vindo ao domínio labTeste.com e o login na maquina cliente' valida toda a topologia."

#### Maquina Cliente:

<br>

<img width="541" height="365" alt="Imagem1" src="https://github.com/user-attachments/assets/64c48b3a-e00b-48e8-a8de-bd730fc2f656" />

<br>
<br>

### Login: 


<img width="544" height="409" alt="Imagem3" src="https://github.com/user-attachments/assets/7ecc1f08-dc1e-4c72-941f-e5eea7e54c0c" />


<br>

### Agradeço imensamente a todos que contribuíram direta ou indiretamente para a consolidação deste laboratório.



