# Solicitação de Pagamentos — 2T Construções e Hidrogás (HGI)

Sistema de **DRP** (Documento de Requisição de Pagamento) das empresas **2T Construções e Serviços** e **Hidrogás**.
NÃO é o sistema da Sergipe Guindastes (outro repositório, outro Supabase, outro site). Nunca misturar os dois.

## Quem é quem
- Quem pede as coisas é o **Léo**, leigo em tecnologia. Responder em PT-BR simples, passo a passo numerado, sem jargão. Ele já se irritou com instruções técnicas e com pedidos para subir arquivo no GitHub.
- **Claude publica sozinho** no GitHub (o Léo mandou: "faça isso você"). Nunca pedir ao Léo para subir arquivo.
- O **Arthur** é o administrador (master) do sistema: cria o login de cada colaborador e vê tudo.

## Como o sistema é feito
- **Um arquivo só: `publico/index.html`** (~2,3 MB, HTML + CSS + JS + fontes + pdf-lib embutidos). Não há build; edita-se o arquivo direto.
- Banco/login: **Supabase** (projeto "HGI", ref `mixqnkhkaxzyavjrgspd`). A chave pública (`sb_publishable_...`) está no `window.CONFIG` do arquivo e pode ficar lá. **Nunca** colocar chave `service_role`, senhas ou CPFs no repositório (ele é lido pelo GitHub).
- A biblioteca oficial `@supabase/supabase-js` está embutida (`window.SP_REAL`). Há também um **modo de teste local** (`window.SP_LOCAL`, banco falso no localStorage), usado só quando `SUPABASE_URL` é `'local'`. O app escolhe em `lib()`.
- Login: usuário `x` vira o e-mail `x@usuarios.solicitacao-pagamentos.app` (minúsculo). Se o usuário já tiver `@`, usa o e-mail inteiro.
- SQL do banco (tabelas, RLS, funções `criar_drp`, `editar_drp`, `drp_situacao`, `admin_*`): fica fora do repositório. Quem roda SQL no Supabase é o Léo (colando no SQL Editor); entregar comandos testados num Postgres local e dizer que não deu para testar no Supabase real.

## Publicação
- Push em `main` → o Cloudflare (Workers Builds) publica `publico/` (config em `wrangler.jsonc`).
- Site: https://pagamentos-hidrogas-2tconstrucoes-site-para-documentacao.simplecontaff.workers.dev
- O check do Cloudflare costuma aparecer como "failure", mas o conteúdo **é publicado** (leva ~2–3 min). Conferir com `curl` buscando um trecho novo no HTML.
- Commit: `git -c user.name="simplebesteiras11-ctrl" -c user.email="simplebesteiras11-ctrl@users.noreply.github.com" commit ...` e `git -c push.negotiate=true push -q origin main`. Terminar a mensagem de commit com as linhas de atribuição pedidas pelo ambiente.
- Às vezes a ferramenta Bash recusa a primeira tentativa de commit/push com "repita a mesma chamada": repetir uma vez.

## Como testar sem o Supabase
O ambiente do Claude não alcança o Supabase (o Léo recusou liberar o endereço). Para testar:
1. Copiar `publico/index.html` e trocar com regex `SUPABASE_URL:'[^']*',SUPABASE_CHAVE:'[^']*'` por `SUPABASE_URL:'local',SUPABASE_CHAVE:'local'`.
2. Abrir com Playwright (`file://`), entrar com `admin` / `admin123` (só existe no modo local) e testar.
3. Rodar `node --check` no maior `<script>` depois de qualquer edição.
Dizer sempre ao Léo o que foi testado e o que **não** deu para testar no Supabase real.

## O que já existe
- Formulário de solicitação (HIDROGAS e 2T), PDF do DRP com cabeçalho (PROCESSO e IDENTIFICAÇÃO), solicitantes e favorecidos cadastrados, histórico de quem criou/editou e quando, PDFs guardados por versão (visíveis só para o admin, incluindo canceladas/excluídas), lixeira.
- Cadastro de usuários pelo admin (Configurações → Usuários); troca de senha; olhinho para ver a senha; "Lembrar meu usuário".
- Campos com lista predefinida (Setor, Centro de custo, Banco, Tipo de conta, Condições, Forma) têm botão de lista na direita e aceitam digitar.
- PIX: **CPF/CNPJ do favorecido é opcional e a chave PIX por CPF/CNPJ não confere dígito verificador** (pedido do Léo, para não travar). O CPF do solicitante ainda é conferido.
- Campo/coluna de **validade foi removido** do formulário e do PDF (pedido do Léo). A coluna `validade` ainda existe no banco, sem uso.
- Backup: JSON e ZIP (CSV + documentos). Importação de CSV antigo: **não duplica** (ignora o que já existe pelo conteúdo ou pelo código antigo nas observações).

## Estado atual (dez/2026)
- Usuário administrador `Arthurhgi` criado no Supabase (a senha inicial deve ser trocada pelo próprio em "Trocar minha senha"). Existe também um usuário `simplecontaff@gmail.com`.
- 19 solicitantes já cadastrados no banco (SQL rodado pelo Léo; não guardar CPFs aqui).
- Duplicadas de uma importação foram limpas no banco pelo Léo (ficou a mais recente de cada grupo).

## Pendências / ideias
- Confirmar que "Confirm email" está desligado no Supabase (Authentication → Sign In / Providers → Email).
- Notas e planilhas de registros além das solicitações (o Arthur quer "quem criou/editou e quando" também nelas) ainda não existem.
- Opção "Importar backup JSON" na aba Backup ainda não foi feita.

## Visão geral e menu lateral novos (dez/2026)
- `telaPainel` lê todas as solicitações em colunas leves (`lerTudo`, páginas de 1.000) + `drp_historico`, e calcula tudo no navegador (`calculaPainel`). Filtros em `PF`, dados em `PD`. Canceladas ficam fora dos totais.
- Todo número abre o Histórico já filtrado por `irHist(filtros, esp)`; `HF.esp` = filtro extra que aparece como etiqueta (`sits`, `pde`/`pate` = data de pagamento, `campo`+`vals`, `ids`). Regra: a quantidade do cartão tem de ser igual à do Histórico.
- Fila: administrador aprova / marca como paga (rpc `drp_situacao`) com Desfazer. Financeiro vê sem os botões.
- Menu: atalhos com contadores (`MN`, `menuBusca`), Nova por empresa, recolher (`localStorage sp-menu`), troca de tema. "Só criação" não vê contadores nem atalhos.
