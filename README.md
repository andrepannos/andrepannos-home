# Site André Pannos

Código e imagens do site [andrepannos.com.br](https://andrepannos.com.br/).
Repositório: [andrepannos/andrepannos-home](https://github.com/andrepannos/andrepannos-home).

## Como o projeto funciona

O site é estático: HTML, CSS e imagens, sem etapa de build, backend, banco de dados
ou dependências npm. Não é necessário instalar Node.js nem configurar variáveis
de ambiente para visualizar a página principal.

| Caminho | Conteúdo |
| --- | --- |
| `index.html` | Página principal, textos, links, vídeos, metadados SEO e dados estruturados |
| `styles.css` | Estilos e regras de adaptação para celular |
| `Imagens/` | Fotos, identidade visual e imagens adicionais para futuras edições |
| `depoimentos/` | Imagens dos depoimentos exibidos na página |
| `1.png` a `5.png`, `creatorbox-card.png`, `logo.svg` | Artes e recursos visuais, incluindo alternativas não usadas atualmente |
| `og-image.png` | Imagem de compartilhamento em redes sociais |
| `robots.txt`, `sitemap.xml` | Configuração de indexação e mapa do site |
| `vercel.json` | Redirecionamento e encaminhamento da rota `/nix` |
| `AGENTS.md` | Contexto técnico para assistentes que trabalharem neste repositório |

## Começar em outro Mac

Confira se Git e Python 3 estão disponíveis:

```sh
git --version
python3 --version
```

Se algum comando não existir, instale a ferramenta correspondente antes de
continuar. O Git pode solicitar a instalação das ferramentas de linha de comando
da Apple no primeiro uso.

Clone o projeto na pasta que preferir. Não é necessário repetir o nome de usuário
nem o caminho de pastas do computador anterior:

```sh
mkdir -p ~/Projetos
cd ~/Projetos
git clone https://github.com/andrepannos/andrepannos-home.git
cd andrepannos-home
python3 -m http.server 8000 --bind 127.0.0.1
```

Abra <http://127.0.0.1:8000/> no navegador. Para encerrar o servidor, pressione
`Ctrl+C` no terminal. Se a porta estiver ocupada, use outra, como `8001`, tanto no
comando quanto na URL.

O repositório é público: a clonagem não exige login. Para enviar alterações,
autentique o Git com uma conta que tenha acesso de escrita. Se usar o GitHub CLI,
com ele já instalado, execute uma vez em cada computador:

```sh
gh auth login
gh auth setup-git
```

Configure também seu nome e e-mail de autoria no Git caso ainda não estejam
configurados no novo computador.

## Trabalhar nos dois computadores

O GitHub só recebe alterações depois de um commit e de um push. Salvar um arquivo
no editor não o sincroniza com o outro computador.

Antes de começar a trabalhar, dentro da pasta do projeto:

```sh
git status
git pull --ff-only
```

Execute o pull com a cópia local sem alterações pendentes. Se houver trabalho
local, revise e faça commit antes de atualizar; não descarte arquivos para
resolver a sincronização. Se o pull indicar históricos divergentes, concilie as
alterações antes de continuar e não use `push --force`.

Depois das edições, visualize o site localmente, confira a página no desktop e
no celular e revise os arquivos que serão enviados:

O exemplo abaixo pressupõe que você esteja trabalhando na branch `main`:

```sh
git status
git diff
git add -A
git diff --cached --stat
git diff --cached
git commit -m "Descreva a alteração realizada"
git push origin main
git status
```

Antes do commit, confirme que nenhum arquivo privado entrou na seleção. Faça o
push antes de trocar de computador e o pull ao começar no outro. Se estiver
trabalhando em uma branch diferente, envie essa branch e faça a integração com
`main` pelo fluxo de revisão escolhido para a mudança.

## Hospedagem e dependências externas

Há registros de deploys de produção associados à branch `main` no GitHub. O
projeto contém configuração da Vercel em `vercel.json`; um push pode acionar a
publicação conforme a integração configurada. Ao fazer alterações, confira o
resultado no painel de deploys do projeto.

A visualização da página principal usa somente o servidor estático. Já as rotas
abaixo dependem da configuração de hospedagem:

| Rota | Comportamento em `vercel.json` |
| --- | --- |
| `/nix` | Redireciona para `/nix/` |
| `/nix/` | Encaminha para `https://nixstudio.vercel.app/nix/` |
| `/nix/:path*` | Encaminha para o mesmo caminho no projeto externo NIX Studio |

O servidor Python não executa essas regras. O código do projeto externo NIX
Studio não está neste repositório.

Fontes do Google Fonts e vídeos incorporados do YouTube dependem de internet.
Links para Volumaker, Creator Box, comunidade, mentoria e WhatsApp também apontam
para serviços externos; seus códigos e dados não fazem parte deste projeto.

Para usar ferramentas da Vercel em outro computador, autentique-se na conta
correta e vincule o clone ao projeto existente. A pasta `.vercel/` é local e
deve ser recriada pelo vínculo, sem copiar credenciais para o Git. Configurações
de domínio, DNS, permissões e eventuais segredos ficam nos respectivos serviços.

## O que acompanha o clone

O clone contém o histórico de commits enviado ao GitHub, código, configuração
versionada, documentação e imagens versionadas, incluindo recursos adicionais
que não aparecem na página atual.

Os seguintes itens permanecem locais por meio do `.gitignore`:

- `.claude/`: permissões, configuração de execução e cópias de trabalho do assistente.
- `.vercel/`: vínculo local com a conta e o projeto de hospedagem.
- `.env` e `.env.*`: possíveis segredos; modelos `.env.example` e `.env.*.example` podem ser versionados.
- `prints depoimentos/`: cópias de origem dos depoimentos. Na conferência de
  26/10/2026, os 16 arquivos eram idênticos por SHA-256 aos 16 arquivos já
  versionados em `depoimentos/`.
- `.DS_Store` e `node_modules/`: arquivos do sistema e dependências locais.

Credenciais, histórico de conversas dos assistentes e preferências dos
aplicativos não são transportados pelo clone. Não há segredos exigidos pelo
código atual para rodar a página principal.

## Cuidados ao editar

- Preserve a capitalização exata dos nomes de arquivo: `Imagens/` e `.PNG` não
  devem ser renomeados apenas na referência do HTML.
- Mantenha recursos locais com caminhos relativos, sem caminhos como `/Users/...`.
- Ao mudar URLs, identidade ou posicionamento, confira também título, descrição,
  Open Graph, Twitter, JSON-LD, `robots.txt` e `sitemap.xml`.
- Se alterar `styles.css`, atualize a versão na URL do CSS em `index.html` quando
  necessário para invalidar o cache dos visitantes.
- Confira imagens, links, vídeos e layout responsivo antes de publicar. Não há
  uma suíte automatizada de testes neste repositório.
