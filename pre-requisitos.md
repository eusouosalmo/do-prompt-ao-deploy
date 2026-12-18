# O que instalar antes do workshop

No workshop, cada pessoa constrói com a turma uma app do zero usando um agente de IA no próprio notebook. Para não gastar tempo de prática com instalação, prepare o computador antes. Leva de 30 a 45 minutos.

**Rode o [teste do fim](#6-o-teste) e mande o print para quem organiza a sua turma.** Se alguma coisa travar, avise antes do dia.

Funciona em Windows, macOS e Linux. No Windows, não precisa de WSL: tudo roda no PowerShell. Veja [quando vale usar o WSL](#7-opcional-wsl-no-windows).

## 1. Git

| Sistema | Como instalar |
|---|---|
| Windows | Baixe e instale o [Git for Windows](https://git-scm.com/install/windows). Pode aceitar as opções padrão |
| macOS | `xcode-select --install` |
| Linux (Ubuntu/Debian) | `sudo apt update && sudo apt install -y git` |

Depois, configure seu nome e e-mail (os mesmos da sua conta no GitHub):

```
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
```

## 2. GitHub: conta, GitHub CLI e login

1. Crie uma conta em [github.com](https://github.com), se ainda não tiver.
2. Instale o GitHub CLI (`gh`). É com ele que o agente abre os pull requests.

   | Sistema | Como instalar |
   |---|---|
   | Windows | `winget install --id GitHub.cli --source winget` |
   | macOS | `brew install gh` |
   | Linux | Siga as [instruções oficiais para Linux](https://github.com/cli/cli/blob/trunk/docs/install_linux.md) |

3. Feche e abra o terminal, e faça login:

   ```
   gh auth login
   ```

   Responda: **GitHub.com** → **HTTPS** → **Y** (autenticar o Git com suas credenciais do GitHub) → **Login with a web browser**.

O GitHub não aceita mais senha no Git. O `gh auth login` cria um token de acesso e configura o Git para usá-lo, sem você precisar copiar token nenhum. É o caminho que o [próprio GitHub recomenda](https://docs.github.com/en/get-started/git-basics/caching-your-github-credentials-in-git).

Se preferir criar o token na mão, use um [token fine-grained](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) e cole no lugar da senha quando o Git pedir.

## 3. Node.js

Instale a versão LTS (hoje, a 26).

| Sistema | Como instalar |
|---|---|
| Windows e macOS | Baixe o instalador em [nodejs.org](https://nodejs.org/en/download) |
| Linux | Pelo [nvm](https://github.com/nvm-sh/nvm): `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.41.0/install.sh \| bash`, feche e abra o terminal, e rode `nvm install --lts` |

## 4. Editor de código

Qualquer editor serve. Se não tiver um, use o [VS Code](https://code.visualstudio.com/download).

## 5. Um agente de IA de linha de comando

Escolha **um**. Se você já usa um deles, fique com ele. A demonstração do workshop usa o Claude Code, mas tudo funciona com qualquer um.

| Agente | macOS e Linux | Windows (PowerShell) | Conta necessária |
|---|---|---|---|
| [Claude Code](https://code.claude.com/docs/en/setup) | `curl -fsSL https://claude.ai/install.sh \| bash` | `irm https://claude.ai/install.ps1 \| iex` | Plano pago do Claude (Pro ou acima). O plano gratuito não inclui |
| [Codex](https://learn.chatgpt.com/docs/codex/cli) | `curl -fsSL https://chatgpt.com/codex/install.sh \| sh` | `powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 \| iex"` | ChatGPT Plus ou acima. No plano gratuito pode funcionar, com limites baixos |
| [Antigravity CLI](https://antigravity.google/docs/getting-started/?tab=cli) (Google) | `curl -fsSL https://antigravity.google/cli/install.sh \| bash` | `irm https://antigravity.google/cli/install.ps1 \| iex` | Conta Google gratuita, com cota semanal |
| [opencode](https://opencode.ai/docs/) | `curl -fsSL https://opencode.ai/v2/install \| bash` | Use pelo WSL ([seção 7](#7-opcional-wsl-no-windows)) | Tem modelos gratuitos, por tempo limitado e com limite diário |

Depois de instalar, feche e abra o terminal, abra o agente uma vez e faça login: `claude`, `codex`, `agy` ou `opencode`.

**No Windows, apareceu "não é reconhecido" logo depois de instalar?** Feche todos os terminais e abra de novo: o terminal só enxerga programas novos quando é aberto depois da instalação. Se continuar, reinicie o Windows.

**Sem plano pago?** Use o Antigravity ou o opencode. A cota gratuita deles não é publicada e pode acabar antes do fim do workshop. Alguns modelos gratuitos do opencode usam o que você digita para treinar: não coloque dados do trabalho nem dados pessoais.

O Gemini CLI deixou de funcionar com contas gratuitas em junho de 2026. Quem não paga deve usar o Antigravity no lugar.

## 6. O teste

Rode no terminal e mande o print:

```
git --version
git config --global user.name
git config --global user.email
gh auth status
node -v
npm -v
npx skills@latest --help
```

E a versão do seu agente, um destes:

```
claude --version
codex --version
agy --version
opencode --version
```

Cada comando precisa responder com um número de versão, com estas exceções: os dois `git config` mostram o seu nome e o seu e-mail (se não aparecer nada, volte ao [passo 1](#1-git)); o `gh auth status` mostra a sua conta; e o `npx skills` mostra a ajuda da ferramenta de skills (na primeira vez ele pergunta se pode baixar: responda `y`). Se algum der "command not found" ou "não é reconhecido", avise.

As skills que vamos usar, a gente instala junto no workshop.

## 7. Opcional: WSL no Windows

O WSL roda um Linux dentro do Windows. Não é obrigatório. Vale a pena se:

- você já usa o WSL;
- vai usar o opencode, que [recomenda o WSL no Windows](https://opencode.ai/docs/windows-wsl);
- quer o sandbox do Claude Code, que só funciona no WSL.

Para instalar, abra o PowerShell como administrador, rode `wsl --install` e reinicie o computador. Detalhes e problemas comuns estão no [guia da Microsoft](https://learn.microsoft.com/pt-br/windows/wsl/install). Se usar o WSL, faça os passos 1 a 6 dentro do terminal do Ubuntu, seguindo as instruções de Linux. Guarde os projetos na pasta do Linux (`~`), não em `/mnt/c`. No VS Code, instale a [extensão WSL](https://code.visualstudio.com/docs/remote/wsl).

---

Links conferidos em 09/12/2026. Teste do fim revisado em 18/12/2026, depois da primeira turma.
