# Landing page · Nataly Pania

Site institucional de Nataly Pania, esteticista e cosmetóloga em Matão-SP.
Página estática em um único arquivo (`index.html`), com botão de agendamento pelo WhatsApp.

## Rodar localmente

Abra o `index.html` no navegador, ou:

```
docker build -t nataly-site .
docker run --rm -p 8081:80 nataly-site
```

Depois acesse http://localhost:8081

## Deploy no servidor

O container escuta só em `127.0.0.1:8081`, e o Nginx do host encaminha
`nataly.vgsenterprise.world` para ele.

```
docker run -d --name nataly-site --restart unless-stopped -p 127.0.0.1:8081:80 nataly-site
```

## Antes de publicar

- Trocar os depoimentos de exemplo por depoimentos reais (com autorização).
- Substituir os placeholders da galeria e a foto principal.
- Conferir o link do WhatsApp: `https://wa.me/message/VYMDSNJHLQQLI1`.
