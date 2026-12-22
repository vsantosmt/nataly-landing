# Workflow de agendamento · n8n

Recebe os agendamentos do site, cria o evento no Google Calendar e envia confirmação
por e-mail para a cliente e para a Nataly.

A infraestrutura do n8n (container, HTTPS e deploy) fica no repositório `vps-infra`,
na pasta `n8n/`. Este documento descreve só o workflow.

```
Site (formulário) ──POST──► https://n8n.vgsenterprise.world/webhook/agendamento
                                 │
                                 ├──► Google Calendar (checa conflito e cria evento)
                                 ├──► E-mail para a cliente
                                 ├──► E-mail para a Nataly
                                 └──► resposta JSON para o site (200 ou 409)
```

## Credenciais no n8n

| Credencial | Para quê |
|------------|----------|
| Google Calendar OAuth2 | Consultar e criar eventos na agenda da Nataly |
| Gmail OAuth2 (ou SMTP) | Enviar as confirmações |

## Nós do workflow "Agendamento"

1. **Webhook**: `POST`, path `agendamento`, response mode *Respond to Webhook*.
   Em *Options → Allowed Origins (CORS)*: `https://nataly.vgsenterprise.world`.
2. **IF (validação)**: se `body.website` não estiver vazio, é robô: encerrar sem criar nada.
   Exigir `nome`, `email`, `data` e `horario` preenchidos.
3. **Code (horários)**: monta `inicio` e `fim` em `America/Sao_Paulo`.
   ```js
   const b = $json.body;
   const inicio = new Date(`${b.data}T${b.horario}:00-03:00`);
   const fim = new Date(inicio.getTime() + 60 * 60 * 1000); // 1 hora
   return [{ json: { ...b, inicio: inicio.toISOString(), fim: fim.toISOString() } }];
   ```
4. **Google Calendar · Get Many events**: entre `inicio` e `fim`.
5. **IF (horário livre?)**: se houver evento, ir para o nó 6. Se não, ir para o nó 7.
6. **Respond to Webhook (ocupado)**: status `409`, body `{"ok": false, "message": "Esse horário já está ocupado. Escolha outro, por favor."}`.
7. **Google Calendar · Create event**: início e fim do nó 3, título `{{servico}} · {{nome}}`, cliente como convidado.
8. **Gmail · cliente**: confirmação com serviço, data, horário e endereço.
9. **Gmail · Nataly**: aviso de novo agendamento com nome, telefone, e-mail, serviço e observações.
10. **Respond to Webhook (ok)**: status `200`, body `{"ok": true}`.

## Testes antes de ativar

1. Agendar pelo site com seus dados. O evento deve aparecer na agenda.
2. Os dois e-mails devem chegar (conferir o spam).
3. Repetir o mesmo horário: deve aparecer a mensagem de horário ocupado.
4. Preencher o campo `website` (via ferramenta de desenvolvedor): não deve criar nada.

## Versionar o workflow

No n8n, use *Download* para exportar o JSON, e salve em `n8n/workflows/agendamento.json`
neste repositório. Assim as alterações ficam no Git.
