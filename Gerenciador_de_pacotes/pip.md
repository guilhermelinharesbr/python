# pip

---

### Sumário
- [Definição](#definição)
- [Site](#site)

---

#### Definição

O gerenciador de pacotes padrão para Python é o **pip**. Ele permite instalar e gerenciar pacotes que não fazem parte da biblioteca padrão do Python.

O PIP (sigla recursiva para Pip Installs Packages) é o gerenciador de pacotes oficial do Python. Ele funciona como uma "loja de aplicativos" via linha de comando que permite baixar, instalar, atualizar e remover bibliotecas e ferramentas criadas pela comunidade (como o próprio Flask ou o Django) diretamente do repositório oficial chamado PyPI (Python Package Index).

Enquanto o Python já vem com módulos nativos prontos (como math e random), o PIP é a ferramenta que você usa no terminal para trazer recursos externos para dentro dos seus projetos.

Os comandos do PIP são executados diretamente no terminal (Prompt de Comando, PowerShell ou terminal do VS Code/PyCharm), e não dentro do arquivo .py.

---

#### Site

- [Pip site oficial](https://pip.pypa.io/en/stable/)

---

#### Exemplos

Ex. Lista tudo o que está instalado no ambiente:
```bash
pip list
```
Obs: Exibe uma tabela com todos os pacotes instalados e suas respectivas versões.

--

Ex2.0. Instalando o pacote do flask:
```bash
pip install flask
```
Obs: Baixa e instala o Flask e todas as dependências necessárias para ele funcionar.

Ex2.1. Instalando uma versão específica o do pacote do django:
```bash
pip install django==5.1
```

Obs: Garante que o projeto utilize exatamente a versão indicada, evitando incompatibilidades.

--

Ex3. Deinstalando o pacote do flask:
```bash
pip uninstall flask
```

--

Obs: Em ambientes Linux ou macOS, dependendo da configuração do sistema, o comando costuma ser chamado como **pip3** (ex: pip3 install flask) para garantir que o pacote seja instalado especificamente no Python 3.


---
