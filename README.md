# DebDate 📅
DebDate is a robust, portable maintenance tool for Debian, Ubuntu, Linux Mint, and derivatives. It automates updates, cleaning, security checks, and optimization tasks using `apt` and `dpkg`.

**Language / Idioma**: [English](#english-instructions) | [Português](#instruções-em-português)

---

## English Instructions

### Features
- **Portable**: Run it from anywhere.
- **Configurable**: Choose how you want logs (`file`, `stdout`, `none`) and recommendations.
- **Smart Recommendations**: Analyzes execution and suggests fixes.
- **Comprehensive**: Handles System Updates, Cleaning, Security, Optimization, and **Flatpak** management.
- **Modes**: Standard, Zen (Menu), and Pro (Recipe-based).

### Installation
1.  Download or clone the repository.
2.  Run the installer:
    ```bash
    ./install_debdate.sh
    ```
3.  The command `debdate` will be available globally.

### Usage
- **Standard Routine**: Run automatic maintenance.
    ```bash
    debdate
    ```
- **Zen Mode**: Interactive menu.
    ```bash
    debdate zen
    ```
- **Pro Mode**: Use `debdate.pro` recipe file for fine-grained control.
    ```bash
    debdate pro
    ```
- **Uninstall**: Remove DebDate from your system.
    ```bash
    debdate uninstall
    ```

### Configuration
Edit `debdate/debdate.conf` to change log settings, themes (default: red), and language.

---

## Instruções em Português

### Funcionalidades
- **Portátil**: Executa a partir de qualquer pasta.
- **Configurável**: Controla os logs e recomendações.
- **Manutenção Debian**: Utiliza `apt` e `dpkg` para gestão de pacotes e limpeza.
- **Suporte Flatpak**: Atualiza e limpa aplicações Flatpak.
- **Modos**: Standard, Zen (Menu) e Pro (Receita).

### Instalação
1.  Descarrega o repositório.
2.  Executa o instalador:
    ```bash
    ./install_debdate.sh
    ```
3.  O comando `debdate` ficará disponível no terminal.

### Utilização
- **Rotina Padrão**: Executa manutenção automática.
    ```bash
    debdate
    ```
- **Modo Zen**: Menu interativo.
    ```bash
    debdate zen
    ```
- **Modo Pro**: Usa o ficheiro `debdate.pro` para controlo avançado.
    ```bash
    debdate pro
    ```
- **Desinstalar**: Remove o DebDate do sistema.
    ```bash
    debdate uninstall
    ```

### Configuração
Edita o ficheiro `debdate/debdate.conf` para alterar logs, tema (padrão: vermelho) e idioma.
