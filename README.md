# Apoio ao Questionário de Escola — Gestão Escolar

Ferramenta de apoio ao preenchimento do **Questionário de Escola (Registro 10)** do Censo Escolar e a relatórios escolares.

> ⚠️ **Não é um sistema oficial do INEP/Educacenso.** Serve para organizar, conferir e revisar as respostas; o lançamento e o fechamento oficiais devem ser feitos no Educacenso.

Desenvolvida por **Tatiane Oliveira Santos**.

## O que o sistema faz

- Questionário de Escola completo (itens 1 a 59) com validações, erros e avisos, e conferência cruzada (turmas, alunos e profissionais).
- **Login único por e-mail e senha**: um só link para todos; cada usuário vê apenas as escolas atribuídas pelo MASTER. Primeiro acesso com troca de senha obrigatória e **“Esqueci a senha”** com senha temporária liberada pelo MASTER.
- **Painel do MASTER** estilo BI: andamento, filtros interativos, qualidade dos dados, conectividade, infraestrutura, pendências, usuários, avisos e exportação para Excel.
- Aviso de verificação cruzada **Escola ↔ Turma** (turmas no mesmo horário × salas) com relatório de conferência.
- Relatório técnico do **Medidor Educação Conectada** (item 47.1).
- **Modo de manutenção**, QR Code de acesso, rascunho em PDF, modo para celular e ano do Censo automático.

## Estrutura deste repositório

```
/                      ← GitHub Pages (página de entrada do aplicativo)
├── index.html         Abre o sistema em tela cheia e dá o ícone ao iPhone/Android
├── manifest.json      Nome e ícones do aplicativo
├── apple-touch-icon.png · icone-192.png · icone-512.png · icone-maskable-512.png
├── icone-app-512.png  Ícone usado pelo Apps Script (ICONE_URL)
├── assets/icone-app.svg   Ícone em vetor (original)
└── apps-script/       ← Código que vai para o Google Apps Script
    ├── Code.gs        Servidor (planilha, usuários, painel, e-mails)
    ├── Index.html     Telas do sistema
    └── appsscript.json  Manifesto do projeto
```

> O repositório é **público**. Ele contém só código e imagens. **Não envie planilhas, relatórios do Educacenso nem dados de escolas** (o `.gitignore` já bloqueia os tipos mais comuns). As senhas dos usuários ficam na planilha, com hash, e nunca no repositório.

## Como publicar

### 1) Google Apps Script (o sistema em si)
1. Crie uma Planilha Google com a aba **Aspectos_Infraestrutura** (importada pelo sistema) e abra **Extensões → Apps Script**.
2. Em **Configurações do projeto**, marque **Mostrar arquivo de manifesto “appsscript.json”**.
3. Cole o conteúdo de `apps-script/Code.gs`, `Index.html` e `appsscript.json` nos arquivos de mesmo nome.
4. Atualize a planilha: no menu **Apoio ao Questionário de Escola** use **1) Configurar abas do sistema** e **2) Criar ou redefinir usuário MASTER** (e-mail, nome e senha de 6 números).
5. **Implantar → Nova implantação → App da Web**: executar como *você*, acesso para *qualquer pessoa*. Copie a URL que termina em `/exec`.
6. A cada alteração no código: **Implantar → Gerenciar implantações → editar → Nova versão**.

### 2) GitHub Pages (ícone e tela cheia no celular)
1. Envie o conteúdo desta pasta para o repositório (**Add file → Upload files**; arraste as pastas também).
2. Abra `index.html` no GitHub e troque `COLE_AQUI_A_URL_DO_WEB_APP` pela URL `/exec` do passo anterior.
3. **Settings → Pages → Deploy from a branch → `main` / `(root)`**. O endereço será `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.
4. No painel do MASTER (**Usuários → Link único de acesso**), cole esse endereço no campo e clique em **Salvar link** (ou, se preferir, preencha `URL_APP` no `Code.gs`). O link único, os links pessoais, os QR Codes, as mensagens de WhatsApp e os e-mails passam a usá-lo.
5. No iPhone: apague atalhos antigos, abra o endereço do GitHub Pages no Safari e use **Compartilhar → Adicionar à Tela de Início**.

## Configurações no código

| Onde | Constante | Para quê |
|---|---|---|
| `Code.gs` | `ANO_FIXO` | `0` = ano atual automático; informe um ano para fixar |
| `Code.gs` e `Index.html` | `ICONE_URL` | Link direto (raw) do `icone-app-512.png` |
| `Code.gs` | `URL_APP` | Endereço do GitHub Pages (opcional; o campo do painel tem prioridade) |
| `Code.gs` | `NOTIFICAR_POR_EMAIL` | Avisos por e-mail ao MASTER |
| `Code.gs` e `Index.html` | `NOME_SISTEMA` | Nome exibido nas telas |
| `pwa: index.html` | `APP_URL` | URL `/exec` do Web App |

## Limitações conhecidas

- O ícone do iPhone só aparece pela página do GitHub Pages: dentro do Apps Script o ícone da tela inicial não pode ser definido.
- Erros e avisos do painel do MASTER são calculados a partir dos dados já gravados e repetem as principais regras; a tela de cada escola é a referência.
- O Apps Script tem cotas diárias; para muitas escolas e usuários simultâneos, acompanhe o uso.
- Confira as referências legais do relatório do Medidor antes de enviar ao SIMEC.

## Licença

Todos os direitos reservados © Tatiane Oliveira Santos. Defina uma licença antes de permitir o reuso por terceiros.
