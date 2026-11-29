---
title: ChatGPT Plus — preços, modelos e limites (nov/2026)
created: 2026-11-29
tags: [chatgpt, openai, ia, assinatura, tokens, limites, produtividade]
source: https://chatgpt.com/pt-BR/pricing/
status: referência
---

# ChatGPT Plus — preços, modelos e limites

> Resposta curta: no Plus **não existe um "saldo de tokens diário/mensal" divulgado**. O que existe são janelas de uso (5 horas + semana), cotas separadas por ferramenta e — a partir de **dezembro/2026** — uma cota única ChatGPT+Codex **medida em tokens**. A medição confiável é o painel **Configurações → Uso**, não uma conta de mensagens.

## 1. Preços

| Plano | Site (USD) | App Store BR (R$) | Observação |
|---|---|---|---|
| Free | 0 | 0 | texto ilimitado*, recursos limitados |
| Go | 8 | 39,90 | pode incluir anúncios |
| **Plus** | **20** | **99,90** | foco desta nota |
| Pro | 100 / 200 / 500 | 524,90 / 999,90 / 2.599,90 | 3 níveis de uso |
| Business | 25/usuário/mês (20 no anual) | ~100 (Standard) | mínimo 2 usuários |
| Enterprise | sob consulta | — | contrato |

\* "Ilimitado" da OpenAI vem com asterisco: uso razoável e conforme as políticas.

- API é **cobrança separada** por token — não está incluída no Plus.
- Não há plano anual para Plus (somente mensal).
- O valor em reais acima é leitura de terceiros da App Store BR em 26/11/2026; o site oficial injeta o preço via JavaScript e a cobrança final pode variar com impostos/loja. Confira sempre no checkout.

## 2. Modelos que o Plus consegue usar

Fonte: página de preços oficial (snapshot 28/10/2026) + Central de Ajuda OpenAI (atualizada em nov/2026). A disponibilidade muda durante rollouts — **o painel de modelos da sua conta é a fonte final**.

| Modelo | Onde aparece no Plus | Status no Plus |
|---|---|---|
| GPT-6.2 Astra | Work / Codex (web, desktop, mobile) | disponível em rollout |
| GPT-6.2 Sol | Work / Codex; Chat Instant/Thinking em rollout | disponível em rollout |
| GPT-6 Astra | **Work e Codex apenas** | incluído, uso limitado |
| GPT-6.1 Sol | **Work e Codex apenas** | incluído; sem sobretaxa de contexto longo |
| GPT-6.1 Terra | **Work e Codex apenas** | incluído |
| GPT-6 Sol | Chat (Instant, Medium, High) + Work/Codex | incluído |
| GPT-6 Luna | Chat (padrão de Free/Go) + Work/Codex | uso limitado |
| GPT-5.6 Sol / Sol Pro | Chat | "Expandido"; **Sol Pro não está no Plus** |
| GPT-5.6 Terra / Luna | Work / Codex | incluídos; não selecionáveis no chat comum |
| GPT-5 Thinking Mini | Chat | "Expandido" |
| Modelos legados | Chat | sim |

**Fora do Plus:** GPT-6 Pro (alimentado por Astra), Extra High, Ultrafast, Dot e ChatGPT Space — são Pro/Business/Enterprise.

## 3. O que realmente limita o uso

| Recurso | Janela | Valor no Plus | Onde medir |
|---|---|---|---|
| Chat Instant | — | Ilimitado*; **não consome a cota compartilhada a partir de dez/2026** | — |
| Thinking (Medium/High) | não publicada | sem número oficial; ao bater, cai para outro modelo | mensagem de limite / Configurações → Uso |
| Work + Codex | **5 horas + semanal** | precisa ter saldo nas duas janelas | Configurações → Uso; `/status` no CLI |
| Uploads de arquivo | 3 horas | 80 uploads | contador no app |
| Voz ao vivo | 24h deslizante | ~3h; Voz no Desktop usa o budget do Codex (~US$ 0,05/min) | contador no app |
| Geração de imagens | mesma cota do Work/Codex | consome 3–5× mais rápido | Configurações → Uso |
| Tarefas agendadas ativas | simultâneas | 5 | app |

**Estimativas oficiais de mensagens locais por janela de 5h (Plus):** GPT-6 Astra 5–45 · GPT-6.2 Astra 6–50 · GPT-6 Sol 15–150 · GPT-6.2 Sol 17–180 · GPT-6.1 Sol 15–160 · GPT-6.1 Terra 35–285 · GPT-6 Luna 350–3.000. São estimativas, não garantia — tarefas na nuvem, contexto longo e modo Fast gastam mais.

A nova janela de 5h **começa na primeira mensagem enviada após o fim da anterior**, não em horário fixo. A janela semanal é independente: dá para bater o limite de 5h ainda com saldo semanal.

## 4. Como medir sem desperdiçar

**Fonte única da verdade:** `Configurações → Uso` (Settings → Usage) no desktop/web, ou dashboard `https://chatgpt.com/codex/settings/usage`. Mostra % restante, janela de 5h e horário do reset semanal. No Codex CLI, use `/status`.

**Mudança em dezembro/2026:** ChatGPT e Codex passam a compartilhar **uma cota única em tokens**; Instant fica de fora; o % combinado aparece no mesmo painel. OpenAI não publicou o tamanho dessa cota — meça o comportamento real nos primeiros dias.

### Rotina recomendada

1. **Manhã:** anote % de 5h, % semanal e horários de reset.
2. **Antes de tarefa pesada:** se o % estiver baixo, use modelo mais barato ou espere a janela — não "gaste para testar".
3. **Agrupe** o trabalho pesado em uma janela de 5h em vez de espalhar pelo dia.
4. **Use Instant** para perguntas simples: não debita a cota compartilhada.
5. **Escolha o modelo mínimo que resolve:** Luna ≪ Terra < Sol < Astra (ver tabela de taxas abaixo). Astra pode custar ~100× mais por token que Luna.
6. **Evite Fast (2×–2,5×) e Ultrafast (6–8×)** — Plus nem tem Ultrafast.
7. **Enxugue o contexto:** prompt preciso sem histórico redundante, só arquivos relevantes, intervalo de datas limitado, formato/tamanho da resposta definidos.
8. **Aninhe AGENTS.md** e **desative MCP servers** que não está usando — cada servidor injeta contexto e consome cota.
9. **Não troque de modelo achando que recarrega:** o pool é compartilhado.
10. **Ao bater o limite:** esperar reset, comprar créditos ou usar chave de API separada. O suporte da OpenAI **não reseta** limites.

### Planilha de acompanhamento (copiar para nota diária)

| Data/hora | % 5h | Reset 5h | % semanal | Reset semanal | Modelo | Tipo de tarefa | Observação |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

- **Diário:** 2–3 medições (manhã / tarde / noite).
- **Semanal:** conferir se o reset semanal zerou; meta: terminar a semana com folga.
- **Mensal:** a cota incluída **não acumula** — janelas de 5h e semana resetam; não adianta guardar para o mês seguinte. Créditos comprados têm regras próprias (validade/expiração conforme a conta).

## 5. Taxas de crédito por 1M tokens (Standard — Work/Codex)

| Modelo | Input | Input em cache | Output |
|---|---|---|---|
| GPT-6.2 Astra | 200 | 10 | 1.000 |
| GPT-6 Astra | 250 | 25 | 1.250 |
| GPT-6.2 Sol | 50 | 2,5 | 250 |
| GPT-6.1 Sol | 50 | 2,5 | 250 |
| GPT-6.1 Terra | 25 | 1,25 | 125 |
| GPT-6 Sol | 50 | 5 | 250 |
| GPT-6 Luna | 2,5 | 0,25 | 12,5 |
| GPT-5.6 Sol | 100 | 10 | 500 |
| GPT-5.6 Terra | 50 | 5 | 300 |
| GPT-5.6 Luna | 5 | 0,5 | 30 |

Uma tarefa típica com GPT-5.6 Sol usa **2–15 créditos**. Créditos aqui são unidade interna do ChatGPT/Codex — **não** são os mesmos valores da API.

## 6. Armadilhas

- "3.000 mensagens/semana" que aparece em blogs é o limite antigo do **GPT-5 Thinking (2025)**; não vale para GPT-6.
- Trocar de modelo não devolve allowance; reset restaurado não aumenta o limite do plano.
- Imagens e Excel agentico puxam da mesma cota do Work/Codex.
- Créditos pagam uso extra, **não dão acesso a modelos** que o plano não tem.

## 7. Fontes e proveniência

- Página oficial acessada: https://chatgpt.com/pt-BR/pricing/ — bloqueada por verificação anti-bot; conteúdo recuperado do **Wayback Machine, snapshot de 28/10/2026 05:29 UTC**. Os números de preço eram injetados por JS e **não aparecem no snapshot**, por isso os reais vêm de fontes terceiras datadas.
- Central de Ajuda OpenAI (recuperado em 29/11/2026):
  - [What is ChatGPT Plus?](https://help.openai.com/en/articles/6950777-what-is-chatgpt-plus) — US$ 20/mês, limites variáveis.
  - [GPT-6 and other models in ChatGPT](https://help.openai.com/en/articles/20001354-gpt-6-and-other-models-in-chatgpt) — modelos e níveis de pensamento por plano.
  - [Managing usage with GPT-6 Astra in Work and Codex](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-work-and-codex) — janelas de 5h/semanal, estimativas, resets.
  - [Understanding ChatGPT and Codex usage limits](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-usage-limits) — cota única em tokens a partir de dezembro.
- Documentação oficial ChatGPT/Codex: [Pricing (markdown)](https://learn.chatgpt.com/docs/pricing.md) — taxas, multiplicadores, dicas de economia, dashboard.
- Preço em R$: Trendarium (26/11/2026) e Whizi (29/10/2026) — leituras da App Store BR, não fonte oficial.

> Preços, modelos e limites mudam com frequência. Revalide no app antes de decidir qualquer gasto.
