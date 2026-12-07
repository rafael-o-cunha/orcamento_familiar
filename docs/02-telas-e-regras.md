# Telas, comportamento e regras de negócio

Como cada tela se parece, como se comporta e quais regras o sistema aplica.

## 1. Exemplos de tela

Os wireframes mostram o resultado esperado de cada tela; os valores são ilustrativos. O comportamento de cada uma está na seção 2.

### Navegação entre telas

![navegação · 4 telas e 1 dialog](img/navegacao.svg)

A dialog é aberta pelos botões abaixo da grid; Saldos e Parametrização são alcançadas pelo menu.

### Tela de login

![wireframe · tela de login](img/tela-login.svg)

É a única página pública do sistema. A mensagem de erro só aparece depois de uma tentativa inválida.

#### Como o login funciona

1. A tela `login.xhtml` tem `p:inputText` para o login e `p:password` (`redisplay="false"`, `feedback="false"`) para a senha, os dois obrigatórios (`msg_000_003_err`). O formulário é enviado por POST: a senha nunca vai na URL e nunca é gravada em log. Fora do ambiente local, só com HTTPS.
2. O botão Entrar chama `LoginView.entrar()`, que passa pelo `LoginController` até `LoginBusiness.autenticar(login, senha)`. Toda a validação é feita no servidor.
3. O Business busca o usuário por `DS_LOGIN` com `FL_ATIVO = 'S'` (`UsuarioDAO`, SQL com parâmetro nomeado). Se não encontrar, lança `BusinessException("msg_004_001_err")`.
4. Calcula o hash da senha digitada com `MessageDigest.getInstance("SHA-512")` sobre `senha.getBytes(StandardCharsets.UTF_8)` e converte o resultado para hexadecimal minúsculo (128 caracteres). Compara com `DS_SENHA_HASH` usando `MessageDigest.isEqual` (comparação em tempo constante), não com `String.equals`. Se for diferente, lança a mesma `msg_004_001_err`: a mensagem nunca diz se o erro foi no login ou na senha.
5. No sucesso, troca o id da sessão (`HttpServletRequest.changeSessionId()`) para evitar *session fixation*, guarda o `UsuarioModel` (id, nome e login, nunca a senha nem o hash) no `UsuarioLogadoView` (`@Named @SessionScoped`) e redireciona para `lancamentos.xhtml?faces-redirect=true`.
6. A senha digitada não fica guardada: o campo da `LoginView` é limpo logo depois da validação.

Na carga inicial (`02_carga.sql`), o hash é gerado no próprio Oracle com `LOWER(RAWTOHEX(STANDARD_HASH('senha', 'SHA512')))`, que dá o mesmo hexadecimal do Java para senhas com caracteres ASCII.

Observação: SHA-512 sem *salt* é a escolha didática deste projeto. Em sistemas reais, senha usa hash lento e com salt (PBKDF2, BCrypt ou Argon2), e vale discutir isso com o estagiário.

#### Autenticação por sessão

O HTTP não guarda estado entre uma requisição e outra. Quem lembra que o usuário entrou é a sessão HTTP (`HttpSession`), que fica na memória do WildFly. No primeiro acesso o servidor cria a sessão e envia ao navegador o cookie `JSESSIONID` (HttpOnly). O navegador devolve esse cookie em toda requisição, e com ele o servidor encontra a sessão e o `UsuarioLogadoView` com o usuário.

- **10 minutos de inatividade.** No `web.xml`: `<session-config>` com `<session-timeout>10</session-timeout>` e `<tracking-mode>COOKIE</tracking-mode>` (sem `;jsessionid` na URL). Cada requisição renova o prazo; depois de 10 minutos sem nenhuma, o WildFly descarta a sessão.
- **Filtro de autenticação.** O `AutenticacaoFilter` (`@WebFilter`) intercepta todas as páginas, menos `login.xhtml` e os recursos do JSF (`/javax.faces.resource/`). Ele usa `request.getSession(false)`, que não cria sessão, e verifica se há usuário no `UsuarioLogadoView`. Sem sessão ou sem usuário, redireciona para o login com `msg_000_002_avs`.
- **Requisições AJAX.** Quando o pedido é AJAX (cabeçalho `Faces-Request: partial/ajax`), o filtro precisa responder com o redirecionamento do JSF (`<partial-response><redirect url="..."/></partial-response>`); um redirect HTTP comum não muda a tela.
- **Sem cache nas páginas protegidas.** O filtro grava `Cache-Control: no-cache, no-store, must-revalidate`, `Pragma: no-cache` e `Expires: 0`, para que o botão Voltar depois do Sair não mostre a página guardada pelo navegador.
- **Tela aberta depois do prazo.** Um clique numa tela que ficou aberta além dos 10 minutos gera `ViewExpiredException`; ela é mapeada no `web.xml` (`<error-page>`) para o login, com o mesmo aviso.

| Situação | Resultado | Por quê |
| --- | --- | --- |
| Nova aba no mesmo navegador | Continua logado | As abas compartilham o cookie `JSESSIONID` |
| Aba anônima ou outro navegador | Vai para o login | Cada um tem os próprios cookies: sem `JSESSIONID`, o servidor cria uma sessão nova e vazia |
| 10 minutos sem usar | O próximo clique vai para o login com `msg_000_002_avs` | O WildFly descartou a sessão por inatividade |
| Parar e subir o WildFly | Vai para o login | As sessões ficam só na memória do servidor; o cookie antigo aponta para uma sessão que não existe mais |
| Sair e confirmar com Sim | Vai para o login com `msg_004_002_suc` | A sessão é invalidada |
| Voltar no navegador depois de sair | Vai para o login | Páginas sem cache e filtro sem usuário na sessão |

### Confirmação de saída (logout)

![wireframe · confirmação de saída](img/dialog-sair.svg)

Aparece ao clicar em Sair no menu, em qualquer tela interna. O fundo fica bloqueado até o usuário responder.

#### Como o logout funciona

1. O item Sair do menu (`p:menuitem` com `onclick="PF('dlgSair').show()"`) abre um `p:confirmDialog` do template, com o texto `msg_004_003_avs` e os botões Sim e Não.
2. Não fecha a dialog e nada acontece no servidor; o usuário continua na tela.
3. Sim chama `UsuarioLogadoView.sair()`, que executa `ExternalContext.invalidateSession()`: a sessão e o usuário guardado nela deixam de existir. Em seguida redireciona (redirect, não forward) para `login.xhtml?saiu=true`.
4. Como a sessão foi apagada, a mensagem não pode ir por `FacesMessage` guardada nem por Flash, que dependem da sessão. A `login.xhtml` lê o parâmetro `saiu` (`f:viewParam` com `f:viewAction`) e mostra `msg_004_002_suc`.
5. Depois disso, qualquer página protegida cai no `AutenticacaoFilter` e volta para o login.

### Tela de lançamentos

![wireframe · tela de lançamentos](img/tela-lancamentos.svg)

Valores ilustrativos; o clipe na última coluna indica lançamento com anexo.

### Dialog de lançamento (uma só dialog: consulta, inclusão e edição)

![wireframe · dialog de lançamento em modo edição](img/dialog-edicao.svg)

Consulta, inclusão e edição são a mesma `p:dialog`, com o mesmo layout: campos em cima e anexos em duas colunas (lista à esquerda, preview à direita). Só muda o modo: em edição/inclusão os campos e o upload ficam habilitados e aparecem Salvar e Cancelar; em consulta os campos ficam desabilitados e só aparece Fechar. Os limites de upload exibidos vêm da parametrização.

![wireframe · a mesma dialog em modo consulta](img/dialog-consulta-anexos.svg)

A mesma dialog em modo consulta. A linha selecionada na lista define o preview: imagem via `p:graphicImage`, PDF via `p:media`; tipos sem preview mostram `msg_001_019_avs`.

### Tela de saldos

![wireframe · tela de saldos](img/tela-saldos.svg)

Valores ilustrativos; o disponível volta ao limite cheio no primeiro dia de cada mês.

### Tela de parametrização

![wireframe · tela de parametrização em modo consulta](img/tela-parametrizacao.svg)

Ao clicar em Editar, os campos e os botões Salvar/Cancelar habilitam e o Editar desabilita.

## 2. Funcionalidades

O sistema tem quatro telas: Login, Lançamentos (tela inicial após login), Saldos e Parametrização, além da dialog de lançamento usada para consultar, incluir e editar. Um menu superior (`p:menubar`) liga as três telas internas e mostra o usuário logado com a opção Sair.

### 2.1 Login e logout

- Telas e funcionamento detalhados na seção 1: Tela de login, Autenticação por sessão e Confirmação de saída.
- Campos: login e senha, obrigatórios. Botão Entrar.
- A senha é validada no servidor: hash SHA-512 (`java.security.MessageDigest` do Java 8) comparado com `MessageDigest.isEqual`; nunca em texto puro nem em log.
- Sucesso: troca o id da sessão, guarda o `UsuarioModel` no `UsuarioLogadoView` (`@SessionScoped`) e redireciona para `lancamentos.xhtml`.
- A sessão expira após 10 minutos sem uso; o `AutenticacaoFilter` bloqueia as páginas internas sem usuário e redireciona para o login.
- Sair pede confirmação (Sim/Não); Sim invalida a sessão e volta ao login.

Mensagens: `msg_004_001_err` (login ou senha inválidos), `msg_000_002_avs` (sessão expirada, ao cair no login pelo filtro), `msg_004_003_avs` (confirmação do Sair), `msg_004_002_suc` (saída confirmada).

### 2.2 Lançamentos (grid)

- **Filtros** (`p:panelGrid` acima da grid): período (data de / até, padrão = mês corrente), natureza (Receita/Despesa/Todas), escopo (Comum/Pessoal/Todos), forma (Débito/Crédito/Todas), usuário (Todos/Usuário A/Usuário B) e título (contém). Botões Pesquisar e Limpar.
- **Grid** (`p:dataTable` com `LazyDataModel`, `selectionMode="single"`, 10 linhas por página, ordenação por coluna): Data, Título, Natureza, Forma, Escopo, Usuário, Valor (R$, alinhado à direita) e um ícone de clipe quando houver anexo.
- A paginação é feita no banco: o DAO executa SQL nativo.
- **Botões abaixo da grid**:

| Botão | Habilitado quando | Ação |
| --- | --- | --- |
| Novo | Sempre | Abre a dialog em modo inclusão |
| Consultar | Há registro selecionado | Abre a dialog em modo consulta (somente leitura) |
| Editar | Há registro selecionado **e** ele é editável (ano corrente + permissão) | Abre a dialog em modo edição |
| Excluir | Mesma regra do Editar | Pede confirmação (`p:confirmDialog`) e exclui |

O estado dos botões é controlado pela View: o evento `rowSelect`/`rowUnselect` da grid atualiza a seleção e os botões usam `disabled="#{!lancamentoView.podeEditar}"`, com `update` apontando para o painel de botões.

Mensagens: `msg_001_005_avs` (pesquisa sem resultado), `msg_001_004_avs` (confirmação do Excluir), `msg_001_003_suc` (excluído); se o Business recusar a exclusão, `msg_001_007_err` ou `msg_001_008_err`; se o outro usuário já excluiu o lançamento, `msg_001_021_err`. Excluir fica desabilitado durante a requisição (RN22).

### 2.3 Dialog de lançamento (consulta / inclusão / edição)

- Uma única `p:dialog` com um enum de modo na View (`CONSULTA`, `INCLUSAO`, `EDICAO`). Em consulta, todos os campos ficam `disabled` e só o botão Fechar aparece; em inclusão/edição aparecem Salvar e Cancelar.
- Campos: Natureza (Receita/Despesa), Forma (Débito/Crédito), Escopo (Comum/Pessoal), Usuário (preenchido com o logado, somente leitura), Título, Valor, Data, Data de vencimento da fatura (só aparece quando Forma = Crédito, via AJAX) e Descrição.
- **Anexos**: em todos os modos a área fica em **duas colunas**: à esquerda a lista dos arquivos, à direita o preview do anexo selecionado (imagem via `p:graphicImage` + `StreamedContent`; PDF via `p:media`; extensões sem preview (definido pela extensão, no enum TipoPreview) mostram `msg_001_019_avs`). Download (`p:fileDownload`) em todos os modos. Em inclusão/edição, abaixo da lista, `p:fileUpload` (modo avançado) com `sizeLimit`, `fileLimit` e `allowTypes` vindos da parametrização, e Remover em cada linha; arquivos novos ficam pendentes e as remoções só valem ao Salvar.
- Erros de validação e de negócio (`BusinessException`) aparecem em `p:messages` dentro da dialog, e a dialog só fecha em caso de sucesso (`args.validationFailed` / callback param).

Mensagens: `msg_001_001_suc` (incluído), `msg_001_002_suc` (editado), `msg_000_003_err` (campo obrigatório), as das regras RN02, RN05, RN06, RN08, RN11, RN14, RN16, RN19, RN20 e RN21 (coluna Mensagem da seção 3), `msg_001_018_suc` (arquivo anexado), `msg_001_014_err` a `msg_001_016_err` (upload recusado), `msg_001_019_avs` (preview indisponível), `msg_001_021_err` (lançamento excluído por outro usuário), `msg_001_022_err` (anexo removido), `msg_001_023_err` (limites alterados durante a gravação). Salvar e anexar ficam desabilitados durante a requisição (RN22).

### 2.4 Saldos

- Seletor de mês/ano (padrão = mês corrente).
- **Saldo geral (comum)**: total de receitas − total de despesas (comuns e pessoais), acumulado até o fim do mês selecionado, exibido junto do limite mínimo comum.
- **Saldo pessoal de cada usuário**: limite de crédito pessoal vigente no mês, valor consumido no mês e saldo disponível (limite − despesas pessoais do mês), com uma barra de progresso (`p:progressBar`).
- Os valores vêm de um `SaldoHelper` calculado no `SaldoBusiness` com SQL nativo agregado (Dica: `SUM ... GROUP BY`).

Mensagens: `msg_002_001_avs` (nenhum lançamento no mês selecionado).

### 2.5 Parametrização

- Abre em modo consulta; o botão Editar habilita os campos; Salvar e Cancelar encerram a edição.
- Campos: limite de crédito pessoal de cada usuário (**padrão** R$ 1.000,00; a alteração vale do mês corrente em diante), limite mínimo do saldo comum, limite mínimo do saldo pessoal, quantidade máxima de anexos por lançamento, tamanho máximo por arquivo (KB), tipos permitidos e se o anexo é obrigatório em despesas. Nesta versão os tipos permitidos são três checkboxes fixos (JPG, PNG, PDF): marcar ou desmarcar liga ou desliga o `FL_ATIVO` da extensão em `TB_TIPO_ARQUIVO`. A tabela já aceita N extensões, para que no futuro os checkboxes virem um campo de texto onde o usuário digita extensões novas.
- Gravação protegida com `@Version` (bloqueio otimista): se o outro usuário salvou antes, exibe mensagem pedindo para recarregar.

Mensagens: `msg_003_001_suc` (salvo), `msg_003_002_err` (alterado por outro usuário), `msg_003_003_err` a `msg_003_006_err` (validações dos campos).

## 3. Regras de negócio

Todas as regras abaixo são validadas no Business (camada servidor), mesmo que a tela também as aplique. Cada regra tem um código para ser citado em testes, mensagens e revisões.

| Código | Regra | Mensagem |
| --- | --- | --- |
| RN01 | Cada lançamento tem natureza (Receita ou Despesa), forma (Débito ou Crédito), escopo (Comum ou Pessoal), usuário, título, valor, data e descrição. Título, valor, data, natureza, forma e escopo são obrigatórios. | `msg_000_003_err` |
| RN02 | O valor é sempre positivo. O sinal no saldo vem da natureza: receita soma, despesa subtrai. | `msg_001_006_err` |
| RN03 | O usuário do lançamento é sempre o usuário logado no momento da inclusão; não pode ser alterado na edição. | — |
| RN04 | Os dois usuários consultam todos os lançamentos (comuns e pessoais). | — |
| RN05 | Edição e exclusão só são permitidas se a data do lançamento estiver no **ano corrente** (ano do servidor). Na edição, a nova data também deve estar no ano corrente. | `msg_001_007_err`, `msg_001_020_err` |
| RN06 | Lançamento **comum** pode ser editado/excluído pelos dois usuários; lançamento **pessoal** só pelo próprio dono. | `msg_001_008_err` |
| RN07 | **Saldo comum** = Σ todas as receitas − Σ todas as despesas, comuns e pessoais (acumulado). Todo dinheiro sai do comum: despesa pessoal também é um saque do comum. | — |
| RN08 | Toda despesa (comum ou pessoal) só é aceita se `saldo comum − valor ≥ limite mínimo comum`. | `msg_001_009_err` |
| RN09 | Cada usuário tem um **limite de crédito pessoal mensal** (padrão R$ 1.000,00, definido na parametrização). O saldo renova todo mês. Alterar o limite vale do mês corrente em diante; meses anteriores mantêm o limite que estava vigente (histórico em TB_LIMITE_USUARIO). | — |
| RN10 | **Saldo pessoal disponível do mês** = limite pessoal − Σ despesas pessoais do usuário naquele mês (pelo mês da data de efetivação, RN14). | — |
| RN11 | Além da RN08, uma despesa pessoal só é aceita se `saldo pessoal disponível − valor ≥ limite mínimo pessoal`. | `msg_001_010_err` |
| RN12 | Na edição de uma despesa, o valor antigo é devolvido ao saldo antes de validar o novo valor (e o mês antigo é liberado se a data mudar de mês). | — |
| RN13 | Receita pessoal entra no saldo comum (RN07), mas **não aumenta** o limite de crédito pessoal: o saldo pessoal depende só do limite da parametrização, que é custeado pela receita comum. | — |
| RN14 | Despesa no débito sai do saldo na data da compra; despesa no crédito sai na data de vencimento da fatura (quando o dinheiro sai). Essa é a data de efetivação (DT_EFETIVACAO), que define o mês nos saldos comum e pessoal. A data do lançamento continua valendo para a grid, os filtros e a RN05. | `msg_001_011_err` |
| RN15 | Anexos: tipos, tamanho máximo por arquivo e quantidade máxima por lançamento seguem a parametrização; validados no `p:fileUpload` **e** no `AnexoBusiness`. | `msg_001_014_err`, `msg_001_015_err`, `msg_001_016_err` |
| RN16 | Se a parametrização marcar "anexo obrigatório em despesa", uma despesa sem anexo não é salva. | `msg_001_017_err` |
| RN17 | Qualquer usuário pode baixar anexos de qualquer lançamento que consegue consultar. | — |
| RN18 | Excluir é sempre lógico: o lançamento e seus anexos ativos recebem `FL_ATIVO = N` na mesma transação, e o valor volta aos saldos. Nada é apagado do banco nem do disco; registros inativos não aparecem na grid, nos saldos nem na contagem de anexos. | — |
| RN19 | Dois usuários lançando despesas ao mesmo tempo nunca podem, juntos, deixar o saldo comum abaixo do limite mínimo; o conflito é detectado por bloqueio otimista; a operação é recusada e a tela é atualizada (Especificação técnica, Concorrência). | `msg_001_013_err` (conflito de versão no saldo) |
| RN20 | Se o registro foi alterado ou excluído por outro usuário depois de aberto na dialog, a gravação é recusada com mensagem para recarregar (bloqueio otimista; Especificação técnica, Concorrência). | `msg_001_012_err` (lançamento), `msg_003_002_err` (parâmetros), `msg_001_021_err` (excluído), `msg_001_022_err` (anexo removido) |
| RN21 | Despesas são validadas com o limite pessoal e o limite mínimo vigentes no momento da gravação; se outro usuário os alterar durante a operação, ela é recusada e a tela é atualizada. | `msg_001_023_err` |
| RN22 | Salvar, Excluir e anexar ficam desabilitados enquanto a requisição está em andamento, para que um duplo clique não grave duas vezes. | — |

### Exemplo de saldo pessoal

Usuário A, limite R$ 1.000,00, limite mínimo pessoal R$ 0,00, outubro/2026:

| Data | Lançamento | Valor | Disponível após |
| --- | --- | --- | --- |
| 03/10 | Despesa pessoal — Academia | R$ 120,00 | R$ 880,00 |
| 10/10 | Despesa pessoal — Roupa | R$ 450,00 | R$ 430,00 |
| 18/10 | Despesa pessoal — Presente | R$ 500,00 | Recusada (ficaria −R$ 70,00) |
| 01/11 | Novo mês | — | R$ 1.000,00 |

## 4. Mensagens

Toda mensagem exibida ao usuário (sucesso, aviso ou erro) fica em `frontend.properties`, no formato chave = valor. O código nunca escreve o texto: lança a chave, e a View resolve o texto. As seções 2 e 3 indicam a chave usada em cada ponto.

### Padrão da chave

`msg_<tela>_<sequencial>_<tipo>`

| Parte | Valores |
| --- | --- |
| tela | `000` geral · `001` lançamentos (grid e dialog) · `002` saldos · `003` parametrização · `004` login |
| sequencial | `001` a `999` dentro da tela; um número nunca é reaproveitado |
| tipo | `suc` sucesso (`SEVERITY_INFO`) · `avs` aviso (`SEVERITY_WARN`) · `err` erro (`SEVERITY_ERROR`) |

Parâmetros no texto usam `{0}`, `{1}` e são preenchidos com `MessageFormat`.

### Como usar (Dicas)

- Arquivo `src/main/resources/frontend.properties`. No Java 8 o `ResourceBundle` lê `.properties` como ISO-8859-1: usar escapes (`\u00e7`) ou um `ResourceBundle.Control` que leia UTF-8.
- Registrado no `faces-config.xml` como `<resource-bundle>` com `var="msg"`, para uso no XHTML: `requiredMessage="#{msg['msg_000_003_err']}"`.
- `BusinessException` carrega a chave e os parâmetros; a View converte em `FacesMessage` por um `MensagemUtil.adicionar(chave, params...)`, que define a severidade pelo sufixo da chave.

```properties
msg_001_002_suc=Lançamento editado com sucesso.
msg_001_009_err=Saldo comum insuficiente: disponível R$ {0}, limite mínimo R$ {1}.
```

```java
throw new BusinessException("msg_001_009_err", saldoComum, limiteMinimo);
```

### Tabela de mensagens

| Chave | Tipo | Texto | Onde é lançada |
| --- | --- | --- | --- |
| `msg_000_001_err` | Erro | Erro inesperado. Tente novamente ou contate o suporte. | Qualquer exceção não tratada |
| `msg_000_002_avs` | Aviso | Sessão expirada. Faça login novamente. | Filtro de autenticação (2.1) |
| `msg_000_003_err` | Erro | O campo {0} é obrigatório. | Obrigatórios da dialog (2.3, RN01) |
| `msg_001_001_suc` | Sucesso | Lançamento incluído com sucesso. | Salvar na inclusão (2.3) |
| `msg_001_002_suc` | Sucesso | Lançamento editado com sucesso. | Salvar na edição (2.3) |
| `msg_001_003_suc` | Sucesso | Lançamento excluído com sucesso. | Excluir (2.2) |
| `msg_001_004_avs` | Aviso | Confirma a exclusão do lançamento "{0}"? | Confirmação do Excluir (2.2) |
| `msg_001_005_avs` | Aviso | Nenhum lançamento encontrado para o filtro informado. | Pesquisar (2.2) |
| `msg_001_006_err` | Erro | O valor deve ser maior que zero. | RN02 |
| `msg_001_007_err` | Erro | Só é possível editar ou excluir lançamentos do ano corrente. | RN05 |
| `msg_001_008_err` | Erro | Lançamento pessoal só pode ser alterado pelo próprio dono. | RN06 |
| `msg_001_009_err` | Erro | Saldo comum insuficiente: disponível R$ {0}, limite mínimo R$ {1}. | RN08 |
| `msg_001_010_err` | Erro | Saldo pessoal insuficiente em {0}: disponível R$ {1}. | RN11 |
| `msg_001_011_err` | Erro | Informe a data de vencimento da fatura para lançamentos no crédito. | RN14 |
| `msg_001_012_err` | Erro | Registro alterado por outro usuário. Recarregue e tente novamente. | RN20 |
| `msg_001_013_err` | Erro | O saldo foi alterado por outro lançamento. A tela foi atualizada; confira e tente novamente. | RN19 (conflito de versão no saldo) |
| `msg_001_014_err` | Erro | Tipo de arquivo não permitido. Tipos aceitos: {0}. | RN15 |
| `msg_001_015_err` | Erro | O arquivo excede o tamanho máximo de {0} KB. | RN15 |
| `msg_001_016_err` | Erro | Limite de {0} anexos por lançamento atingido. | RN15 |
| `msg_001_017_err` | Erro | Despesa exige ao menos um anexo. | RN16 |
| `msg_001_018_suc` | Sucesso | Arquivo {0} anexado. | Upload (2.3) |
| `msg_001_019_avs` | Aviso | Preview indisponível para este tipo de arquivo. Use Baixar. | Preview na consulta (2.3) |
| `msg_001_020_err` | Erro | A data do lançamento deve estar no ano corrente. | RN05 (nova data na edição) |
| `msg_001_021_err` | Erro | Este lançamento foi excluído por outro usuário. A tela foi atualizada. | Editar ou excluir (2.2, 2.3), RN20 |
| `msg_001_022_err` | Erro | Anexo não encontrado; ele pode ter sido removido por outro usuário. A tela foi atualizada. | Baixar ou ver preview (2.3), RN20 |
| `msg_001_023_err` | Erro | Os limites foram alterados por outro usuário durante o lançamento. A tela foi atualizada; confira e tente novamente. | Salvar na dialog (2.3), RN21 |
| `msg_002_001_avs` | Aviso | Nenhum lançamento no mês selecionado. | Trocar mês (2.4) |
| `msg_003_001_suc` | Sucesso | Parâmetros salvos com sucesso. | Salvar (2.5) |
| `msg_003_002_err` | Erro | Parâmetros alterados por outro usuário. Recarregue e tente novamente. | Salvar (2.5), RN20 |
| `msg_003_003_err` | Erro | O limite pessoal não pode ser negativo. | Salvar (2.5) |
| `msg_003_004_err` | Erro | O tamanho máximo deve ser maior que zero. | Salvar (2.5) |
| `msg_003_005_err` | Erro | A quantidade máxima de anexos deve ser ao menos 1. | Salvar (2.5) |
| `msg_003_006_err` | Erro | Selecione ao menos um tipo de arquivo. | Salvar (2.5) |
| `msg_004_001_err` | Erro | Login ou senha inválidos. | Entrar (2.1) |
| `msg_004_002_suc` | Sucesso | Sessão encerrada. | Sair (2.1) |
| `msg_004_003_avs` | Aviso | Deseja realmente sair do sistema? | Sair do menu (1, Confirmação de saída) |

## 5. Decisões registradas

- Receita pessoal não aumenta o saldo pessoal; o saldo pessoal vem do limite, custeado pela receita comum (RN13).
- Despesa no crédito entra nos saldos pela data de vencimento da fatura, quando o dinheiro sai (RN14, coluna `DT_EFETIVACAO`).
- Mudança do limite pessoal vale do mês corrente em diante; meses passados mantêm o limite da época (RN09, histórico em `TB_LIMITE_USUARIO`).
- Exclusão lógica em lançamento, anexo, tipo de arquivo e parâmetros (`FL_ATIVO`); anexos inativos mantêm o arquivo em disco (RN18).
- Tipos de arquivo: três checkboxes na tela nesta versão, mas o banco guarda N extensões em `TB_TIPO_ARQUIVO`, pensando num campo de texto no futuro. As regras de upload ficam em `TB_PARAMETRO_ANEXO`, separadas dos limites de saldo.
