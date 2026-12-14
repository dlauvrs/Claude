# Project Contas — briefing para outro Claude

Documento de transferência. Leia inteiro antes de mexer em qualquer coisa.
Última atualização: 2026-12-14.

---

## 1. O que é

Agente financeiro autônomo do Daniel (dono de duas empresas em Belo Horizonte).
Monitora uma caixa de email dedicada, identifica contas a pagar, classifica por
empresa, grava numa planilha e manda três resumos por dia. Em produção desde
10/06/2026. Já processou ~2.100 lançamentos.

**O problema que resolve:** boletos chegam por email misturados com lixo, em nome
de quatro "donos" diferentes (duas empresas, o Daniel pessoa física e terceiros).
Antes, ele controlava tudo numa planilha manual preenchida à mão.

---

## 2. Como roda (importante)

**Não é um servidor.** São quatro *routines* do Claude Code — agentes agendados que
rodam na nuvem da Anthropic. Cada execução:

1. clona o repo `dlauvrs/Claude` do GitHub
2. lê um arquivo `project_contas/routines/N_*.md` (o "cérebro" daquela routine)
3. executa o procedimento descrito lá, usando `scripts/google_client.py` para falar
   com Gmail e Sheets
4. morre

O prompt gravado na routine é só um bootstrap de 6 linhas que diz "leia o arquivo X
e faça o que está escrito". **Toda a lógica mora nos arquivos .md do repo.** Para
mudar comportamento: edite o .md, commit, push. Vale na execução seguinte. Não mexa
no prompt da routine.

As routines rodam independentes do computador do Daniel — ele pode estar com o Mac
desligado.

### As quatro routines

| Routine | Cron (UTC) | Horário BH | O que faz |
|---|---|---|---|
| `contas-ingestao` | `7 1,11,13,15,17,19,21,23 * * *` | 8h–22h, 2/2h | lê email, classifica, grava |
| `contas-brief-manha` | `58 10 * * 1-5` | dias úteis 7h58 | resumo do dia (segunda: da semana) |
| `contas-lembrete-tarde` | `58 18 * * *` | 15h58 | checklist do que vence hoje |
| `contas-fechamento-noite` | `58 21 * * *` | 18h58 | pago hoje / aberto / próximos dias |

**Cron é interpretado em UTC. BH = UTC−3.** Errar isso desloca tudo em 3 horas.

IDs: ingestao `trig_01S7cQ3RaGQdQHsSASf6F37z`, brief `trig_018KD7a6TQHfWg6Y2jYZDnWv`,
lembrete `trig_01JCwtUnLadYzd1WusUp6UQR`, fechamento `trig_01Ty6yQUwT6J2vJnRaGHjgg4`.
Environment: `env_01FEdpwfD4S6ErzpE6Ghd2wM` (guarda as env vars de credencial).
Gerencie pela tool `RemoteTrigger` — o schema da API está na memória
`reference_routines_trigger_api`.

As três routines de resumo **rodam a ingestão como passo 0**, para resumir dados
frescos e não cobrar conta que o Daniel acabou de confirmar.

---

## 3. As quatro categorias

Toda conta cai em exatamente uma. Cada uma é uma aba da planilha.

| Aba | Quem | Documento |
|---|---|---|
| `minas_sucata` | Minas Sucata | CNPJ 09.570.084/0001-73 |
| `minas_japan` | Minas Japan — **razão social "Brum & Dias"** | CNPJ 34.315.695/0001-12 |
| `daniel` | Daniel, pessoa física | CPF dele |
| `outros` | sócios (Caio e Claudinéia, casados), condomínio, terceiros | CPFs deles |

**Regra mestra: classifique pelo SACADO (quem paga), nunca pelo beneficiário.**
A Cemig é beneficiária de uma conta de luz; o sacado é quem deve.

Caio e Claudinéia são sócios das duas empresas; as contas pessoais dos dois vão
juntas em `outros` com `identificador_destino: caio`.

---

## 4. Dados

**Planilha** `14P3Hs8bnWpI42T3wHvxZ1g0QEIvNIPtDxGaZ2cMXvH8` — abas:
`minas_sucata`, `minas_japan`, `daniel`, `outros`, `resumo`, `config`.

As quatro abas de conta têm o mesmo schema (colunas A–O):
`id, tipo, status, descricao, fornecedor_cliente, valor, vencimento, data_pagamento,
categoria, email_id, pdf_drive_url, linha_digitavel, identificador_destino,
criado_em, observacoes`

- `tipo`: `pagar` ou `receber` (existem recebíveis! não marque como "pago" junto)
- `status`: `aberto`, `pago`, `movida` (reclassificada), `descartada`/`invalido`/
  `nfe_sem_cobranca` (ruído)
- `vencimento`/`data_pagamento`: ISO `YYYY-MM-DD`
- `valor`: número com ponto decimal

**A aba `config` é a fonte de verdade de configuração**, em pares chave/valor:
- `identidades_json` — CNPJs, CPFs, endereços, senhas de boleto, regras de
  classificação, "contas conhecidas" de cada pessoa
- `destinatarios_json` — quem recebe quais resumos

Mudar regra de classificação = editar `identidades_json` na aba config, via API.
Não precisa de deploy, vale na próxima execução.

---

## 5. Interface com o Daniel

**Tudo por email.** Caixa do agente: `assistentepessoalcontas@gmail.com`.
Resumos vão para `daniellauvrs0@gmail.com`.

Ele confirma pagamento **respondendo o email em linguagem natural** ("paguei a 1 e
a 3", "a cemig tá paga"). A ingestão interpreta, localiza as contas abertas que
batem e dá baixa. Se a referência for ambígua, a regra é **perguntar, não chutar**.

`minasjapan@gmail.com` recebe uma versão filtrada só da Japan.

⚠️ **`minassucata@hotmail.com` está BLOQUEADO para envio** (decisão do Daniel,
14/09/2026). Há uma trava no código (`DESTINATARIOS_BLOQUEADOS` em
`google_client.py`) que recusa esse endereço em qualquer envio, inclusive respostas.
Emails *recebidos* de lá continuam sendo processados (o Caio encaminha boletos), mas
pedidos de ação vindos de lá não são executados nem respondidos. **Não reverta sem
o Daniel pedir explicitamente.**

---

## 6. Ferramenta: `scripts/google_client.py`

CLI que faz toda a integração Google. Sempre imprime JSON em stdout.

```
list_unread                              get_config --chave X
get_message --id X                       read_sheet --aba X
get_attachment --message-id X --attachment-id Y --out /tmp/f.pdf
mark_read --id X                         append_row --aba X --json '{...}'
trash --id X                             update_row_by_id --aba X --id N --json '{...}'
archive --id X --label NOME
send_email --to X --subject Y --body-file Z [--in-reply-to MSGID]
```

Também expõe `send_email_with_attachments()` em Python, para reenviar boletos.

Credenciais via env vars: `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`,
`GOOGLE_REFRESH_TOKEN`, `SHEETS_ID`, `GMAIL_DONO`. OAuth de usuário (não service
account) porque precisa ler a caixa de email. O app OAuth está publicado no Google
Cloud (projeto `agente-contas`), então o refresh_token não expira.

Rodar local: `.venv` em `project_contas/` (Python 3.9). As credenciais estão em
`Credenciais e Outros/project_contas_token.json`, fora do git.

---

## 7. Regras de negócio que custaram caro descobrir

Essas vieram de erros reais em produção. Respeite-as.

**CDL/BH — o Código Associado decide a empresa.** `1079038` = Minas Sucata
(R$ 3.700–4.300/mês); `1111826` = Brum & Dias = Minas Japan (R$ 560–640/mês). As
duas vencem dia 12 e o assunto do email já traz "Associado - XXXXXXX". O agente
errou isso por 4 meses.

**Senha de boleto: teste 6, 5, 4 e 3 primeiros dígitos** do CNPJ/CPF de *todas* as
identidades. A CDL usa 6 (Japan=`343156`, Sucata=`095700`). Faltar o padrão de 6 foi
a causa raiz do erro acima: o PDF não abria, o agente não lia o sacado e classificava
por eliminação. **Se a senha de uma identidade abre o PDF, isso é indício forte de
que o sacado é aquela identidade.**

**Nunca classifique por eliminação.** Sem sacado confirmado, grave em `outros` com
`identificador_destino: desconhecido` e observação explicando.

**Regra de ouro anti-ruído:** sem valor, sem vencimento e sem linha digitável = não é
conta. Cotações de clientes, extratos parciais diários de cartão e DANFEs sem
cobrança são lixo. O agente já poluiu a planilha com 25 linhas assim.

**Lixo → lixeira do Gmail** (recuperável 30 dias). **NFe sem cobrança → arquivar com
etiqueta `agente/nfe`** (nunca lixeira, tem valor contábil). Na dúvida → `mark_read`
e deixa na caixa.

**Rua Rio Pomba 1725 é ambíguo**: é endereço da Minas Japan *e* da casa do Caio. O
endereço sozinho não decide — só o CNPJ/CPF do sacado decide.

**"Auto Japan" nos nomes de fornecedor é uma revenda**, não a Minas Japan.

**Duas contribuições ADLEX de R$ 100 no mesmo dia não são duplicata** — uma é da
empresa, outra do Caio pessoa física. Vem assim todo mês.

---

## 8. Armadilhas técnicas

**Conferir valor pelo código de barras** é a melhor validação independente, mas tem
dois formatos e eu errei o segundo:

- **47 dígitos (boleto bancário)**: últimos 14 = fator de vencimento (4) + valor (10).
  `data = 2025-02-22 + (fator − 1000) dias` (a Febraban resetou o fator em 21/02/2025).
- **48 dígitos (arrecadação: DARF, DAS, FGTS, concessionária)**: tem **dígitos
  verificadores intercalados**. Remova o último de cada bloco de 12 →
  `"".join(d[i:i+11] for i in range(0,48,12))` → 44 dígitos → valor = `[4:15]`.
  Ler direto dos 48 dígitos dá valor errado e gera alarme falso.

Valide o decodificador contra um caso de valor conhecido antes de confiar nele.

**Fatura de cartão vem com valor zerado no código de barras** (Inter, Santander).
É normal — o titular digita o valor ao pagar. Não é divergência.

**Google Sheets devolve data como número serial** no `UNFORMATTED_VALUE` (dias desde
1899-12-30). `read_sheet` já converte. Ler sem `UNFORMATTED_VALUE` quebra valores com
vírgula decimal brasileira.

**Assunto de email precisa de RFC 2047 base64** ou emoji vira mojibake.

**IDs antigos da v1 não são numéricos** (`c-1775760228418-tpx0j`), então o cálculo de
próximo id tem que ignorar o que não converte para int.

---

## 9. Estado atual (14/12/2026)

- ~2.130 lançamentos na planilha. As 4 routines rodaram com sucesso hoje.
- **32 contas em aberto já vencidas, R$ 44.206,52.** Pode ser só falta do Daniel
  confirmar pagamento (o agente só dá baixa quando ele responde), mas vale perguntar.
- Pendência de segurança conhecida: o remote do git tem um PAT do GitHub em texto
  plano na URL. Recomendado migrar para keychain e revogar.

## 10. Como o Daniel trabalha

Fala português. Pede as coisas de forma curta e direta ("me manda o boleto da
mapfre", "lista as contas de 1/11 a 10/11"). Espera que você **verifique antes de
afirmar** — ele já pediu explicitamente "não invente valores, preciso disso rodando
corretamente".

Quando o pedido dele for ambíguo (existem três Mapfre em aberto, duas CDL no mesmo
dia), a resposta certa quase sempre é **entregar as opções identificadas** em vez de
escolher uma ou devolver uma pergunta.

Quando você errar, corrija de forma explícita. Já aconteceu de eu dar um palpite
errado sobre classificação e ter que desdizer na mensagem seguinte — ele reage bem
a isso, desde que a correção venha com a evidência.
