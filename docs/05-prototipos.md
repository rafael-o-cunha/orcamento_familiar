# Protótipos de tela

Só os prints das telas, para consulta rápida durante o desenvolvimento. O comportamento de cada tela, as regras e as mensagens estão em [Telas e regras de negócio](02-telas-e-regras.md). Os valores são ilustrativos.

## 1. Navegação entre telas

![navegação · 4 telas e 1 dialog](img/navegacao.svg)

## 2. Login

Única página pública. Funcionamento do login e da sessão em [Telas e regras de negócio](02-telas-e-regras.md#tela-de-login).

![wireframe · tela de login](img/tela-login.svg)

## 3. Confirmação de saída (logout)

Abre ao clicar em Sair no menu, em qualquer tela interna.

![wireframe · confirmação de saída](img/dialog-sair.svg)

## 4. Lançamentos (tela inicial)

![wireframe · tela de lançamentos](img/tela-lancamentos.svg)

## 5. Dialog de lançamento

Uma só `p:dialog` para consulta, inclusão e edição, sempre com o mesmo layout: campos em cima e anexos em duas colunas (lista à esquerda, preview à direita). Só o modo muda o que fica habilitado.

### 5.1 Modo inclusão / edição

![wireframe · dialog de lançamento em modo edição](img/dialog-edicao.svg)

### 5.2 Modo consulta

![wireframe · a mesma dialog em modo consulta](img/dialog-consulta-anexos.svg)

| Modo | Campos | Anexos | Botões |
| --- | --- | --- | --- |
| Inclusão | Vazios e habilitados | Upload, Remover, Baixar, preview | Salvar, Cancelar |
| Edição | Preenchidos e habilitados (só ano corrente) | Upload, Remover, Baixar, preview | Salvar, Cancelar |
| Consulta | Preenchidos e desabilitados | Baixar, preview | Fechar |

## 6. Saldos

![wireframe · tela de saldos](img/tela-saldos.svg)

## 7. Parametrização

![wireframe · tela de parametrização em modo consulta](img/tela-parametrizacao.svg)

Ao clicar em Editar, os campos e os botões Salvar/Cancelar habilitam e o Editar desabilita.
