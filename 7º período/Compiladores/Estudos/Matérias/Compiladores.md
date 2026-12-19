---
tipo: matéria
período: 7º
professor: 
tags:
  - matéria
---

# Compiladores

| | |
|---|---|
| **Período** | 7º |
| **Professor** | |
| **Horário** | |
| **Canvas** | material e entregas ficam lá; entrega final pelo SGA |

## Como é avaliado

- Trabalhos práticos (PA1..PAn) construindo um compilador da linguagem **Cool**
- O PA1 é individual; do PA2 em diante pode ser em equipe de até 4

## Ferramentas e ambiente

O compilador da disciplina só roda em **Linux x86**. Mac ARM não roda, nem em VM.

- Material da disciplina: arquivo `x86_64.u` (Canvas) → instalado em `/var/tmp/cool`
- O caminho `/var/tmp/cool` é **obrigatório**, senão o simulador SPIM não acha o trap handler
- Dependências: `g++ make csh sharutils flex bison`

### Onde eu rodo isso

O WSL desta máquina está com o serviço `WSLService` **desativado** (erro
`0x80070422`). Religar exige PowerShell como administrador:

```powershell
Set-Service -Name WSLService -StartupType Manual
Start-Service WSLService
```

Enquanto isso, uso um **GitHub Codespace** no repo `JcKser/Academic-Portfolio`
(Ubuntu x86_64, roda no navegador, 60h grátis por mês). Lembrar de **parar** o
codespace em `github.com/codespaces` quando terminar, senão consome a cota.

### Receita de instalação do zero

```bash
sudo apt-get update
sudo apt-get install -y g++ make csh sharutils flex bison

sudo mkdir -p /var/tmp/cool && sudo chown $(whoami) /var/tmp/cool
cp x86_64.u /var/tmp/cool/
cd /var/tmp/cool && uudecode x86_64.u && tar xpf x86_64.tar.gz && make install
```

### Ciclo de trabalho de cada PA

```bash
mkdir -p ~/PAn && cd ~/PAn
make -f /var/tmp/cool/assignments/PAn/Makefile   # gera o esqueleto
make test                                        # compila e roda no spim
```

Entrega sempre no formato `.u`:

```bash
cd .. && tar cvzf PAn.tar.gz PAn
uuencode PAn.tar.gz PAn.tar.gz > PAn.u && rm PAn.tar.gz
```

## Bibliografia

- `cool-manual.pdf` — a referência de sintaxe, é o que mais se usa
- `cool-tour.pdf` — visão geral da linguagem
- `cool-runtime.pdf` — como o código gerado roda
- `cool-paper.pdf`

Todos em `Academic-Portfolio/7º período/Compiladores/Trabalho 1/docs/`.

## Trabalhos

- [[TP1 - Interpretador de máquina de pilha]]
