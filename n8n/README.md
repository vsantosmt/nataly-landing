# Agendamento automático · n8n

Recebe os agendamentos feitos no site da Nataly, cria o evento no Google Calendar
e envia confirmação por e-mail para a cliente e para a Nataly.

```
Site (formulário) ──POST──► n8n (webhook) ──► Google Calendar ──► E-mail (cliente + Nataly)
                                  │
                                  └──► resposta JSON para o site (ok / 409 horário ocupado)
```

Não usa a API do WhatsApp. O número de WhatsApp continua para atendimento humano.

---

## 1. Subir o n8n no servidor

```
cd n8n
cp .env.example .env      # e preencha as senhas e a chave de criptografia
docker compose up -d
```

Depois, no Nginx do host:

```
sudo cp nginx-n8n.conf /etc/nginx/sites-available/n8n
sudo ln -s /etc/nginx/sites-available/n8n /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

No Cloudflare, crie o registro **A** `n8n` apontando para o IP do servidor (DNS only).

> **HTTPS é obrigatório:** o formulário do site chama o webhook por HTTPS. Instale o
> certificado com Certbot (`sudo certbot --nginx -d n8n.vgsenterprise.world`) antes de testar.
> Se usar o proxy da Cloudflare, configure o SSL em **Full (strict)**.

Acesse `https://n8n.vgsenterprise.world` e crie o usuário administrador.

---

## 2. Credenciais a criar no n8n

| Credencial | Onde obter | Para quê |
|------------|-----------|----------|
| Google Calendar OAuth2 | Google Cloud Console → API Calendar → OAuth | Criar e consultar eventos |
| Gmail OAuth2 (ou SMTP) | Mesmo projeto Google, ou Resend/SendGrid | Enviar e-mails |

Ao criar a credencial do Google, use a conta que é dona da agenda da Nataly.

---

## 3. Montar o workflow "Agendamento"

Crie um workflow chamado **Agendamento** e adicione os nós nesta ordem:

**Nó 1 · Webhook**
- Método: `POST`
- Path: `agendamento` (a URL final fica `https://n8n.vgsenterprise.world/webhook/agendamento`)
- Response Mode: **Using 'Respond to Webhook' Node**
- Em *Options → Allowed Origins (CORS)*: `https://nataly.vgsenterprise.world`

**Nó 2 · IF (validação)**
- Condição: `{{ $json.body.website }}` *is empty*. Se não estiver vazia, é um robô: encerre sem criar nada.
- Condição extra: `{{ $json.body.nome }}`, `email`, `data` e `horario` *are not empty*.

**Nó 3 · Code (monta início e fim)**
```js
const b = $json.body;
const inicio = new Date(`${b.data}T${b.horario}:00-03:00`);
const fim = new Date(inicio.getTime() + 60 * 60 * 1000); // 1 hora; ajuste por serviço
return [{ json: { ...b, inicio: inicio.toISOString(), fim: fim.toISOString() } }];
```
> A duração pode variar por serviço: troque o valor de 60 minutos conforme o tipo.

**Nó 4 · Google Calendar · Get Many events**
- Calendar: o calendário da Nataly
- Time Min: `{{ $json.inicio }}` · Time Max: `{{ $json.fim }}`

**Nó 5 · IF (horário livre?)**
- Se o resultado do nó 4 tiver algum item, o horário está ocupado → vá para o nó 5b.

**Nó 5b · Respond to Webhook** (ocupado)
- Status: `409`
- Body JSON: `{"ok": false, "message": "Esse horário já está ocupado. Escolha outro, por favor."}`

**Nó 6 · Google Calendar · Create event** (horário livre)
- Start/End: `{{ $json.inicio }}` / `{{ $json.fim }}`
- Summary: `{{ $json.servico }} · {{ $json.nome }}`
- Description: observações e telefone
- Attendees: o e-mail da cliente (a agenda envia o convite)

**Nó 7 · Gmail (ou SMTP) · enviar para a cliente**
- To: `{{ $json.body.email }}`
- Assunto: `Agendamento confirmado · Nataly Pania`
- Corpo: serviço, data, horário, endereço e um link para reagendar via WhatsApp

**Nó 8 · Gmail (ou SMTP) · enviar para a Nataly**
- To: e-mail da Nataly
- Assunto: `Novo agendamento: {{ $json.servico }}`
- Corpo: nome, telefone, e-mail, serviço, data, horário e observações

**Nó 9 · Respond to Webhook** (sucesso)
- Status: `200`
- Body JSON: `{"ok": true}`

Ative o workflow (toggle **Active**). Enquanto estiver em modo de teste, use a URL de *Test*.

---

## 4. Testar antes de publicar

1. Envie um agendamento pelo site com seus próprios dados.
2. Confirme que o evento apareceu no Google Calendar.
3. Confirme que os dois e-mails chegaram (verifique o spam).
4. Repita no mesmo horário: deve aparecer a mensagem de horário ocupado.
5. Tente enviar com o campo `website` preenchido via ferramenta de desenvolvedor: não deve criar nada.

---

## 5. Manutenção

- **Mudar serviços ou horários:** edite as `<option>` do formulário em `index.html`.
- **Mudar o e-mail da Nataly ou a agenda:** edite o nó correspondente no n8n, sem mexer no site.
- **Versionar o workflow:** no n8n, exporte em *Download* (JSON) e salve em `n8n/workflows/`
  dentro deste repositório. Assim cada alteração fica no Git.
- **Backup:** faça backup do volume `pg_data` (banco) e de `n8n_data` (credenciais, criptografadas com `N8N_ENCRYPTION_KEY`).
  Guarde a chave de criptografia em um lugar seguro fora do servidor.

---

## 6. Próximo passo

Quando este fluxo estiver estável, o mesmo workflow pode ser ligado ao WhatsApp Cloud API:
o nó de WhatsApp Trigger recebe a mensagem, e o fluxo de agendamento é reaproveitado.
