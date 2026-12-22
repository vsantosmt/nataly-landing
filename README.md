# Nataly Pania · Landing page

Site institucional de **Nataly Pania**, esteticista e cosmetóloga em Matão-SP.
Apresenta os serviços (limpeza de pele, design de sobrancelhas e coloração) e
leva a cliente ao WhatsApp para agendar.

Página estática, em um único arquivo (`index.html`), sem dependências de build.

---

## Sumário

- [Estrutura do projeto](#estrutura-do-projeto)
- [Tecnologias](#tecnologias)
- [Identidade visual](#identidade-visual)
- [Seções da página](#seções-da-página)
- [Animações](#animações)
- [Rodar localmente](#rodar-localmente)
- [Rodar com Docker](#rodar-com-docker)
- [Deploy no servidor](#deploy-no-servidor)
- [Como editar o conteúdo](#como-editar-o-conteúdo)
- [Checklist antes de publicar](#checklist-antes-de-publicar)
- [Próximos passos](#próximos-passos)

---

## Estrutura do projeto

```
.
├── index.html     # Página completa (HTML, CSS e JavaScript em um arquivo)
├── Dockerfile     # Imagem baseada em nginx:alpine que serve o index.html
├── .gitignore     # Arquivos que não devem ir para o repositório
└── README.md      # Esta documentação
```

---

## Tecnologias

- **HTML5** semântico, com `lang="pt-BR"` e meta tags de descrição.
- **CSS** com variáveis (`:root`), Grid e Flexbox, sem framework.
- **JavaScript** puro, usado para as animações ao rolar e o comportamento do cabeçalho.
- **Google Fonts:** Cormorant Garamond (títulos) e Inter (textos).
- **Docker:** imagem `nginx:alpine` para servir a página.

---

## Identidade visual

A paleta e o tom foram baseados no perfil do Instagram (`@natalygpania`), com
fotos em tons neutros e destaques em bege-acastanhado.

| Papel            | Variável     | Cor       |
|------------------|--------------|-----------|
| Fundo principal  | `--cream`    | `#f7f3ee` |
| Fundo secundário | `--sand`     | `#ebe2d6` |
| Destaque         | `--taupe`    | `#b09a84` |
| Destaque escuro  | `--taupe-dark` | `#7d6a56` |
| Texto            | `--ink`      | `#2b2623` |
| Texto secundário | `--muted`    | `#6f655d` |
| WhatsApp         | `--wa`       | `#25d366` |

Todas as cores estão no bloco `:root` do CSS. Para mudar a paleta inteira, basta
alterar essas variáveis.

---

## Seções da página

1. **Cabeçalho fixo:** logo, links de navegação e botão "Agendar".
2. **Início (hero):** título, descrição e botão "Agendar pelo WhatsApp".
3. **Sobre:** formação, experiência e valores de atendimento.
4. **Serviços:** três cards (limpeza de pele, design de sobrancelhas e coloração).
5. **Trabalhos:** galeria de antes e depois (placeholders a substituir).
6. **Depoimentos:** três depoimentos (**exemplos, a substituir**).
7. **Dúvidas frequentes:** perguntas em formato de sanfona.
8. **Chamada final:** bloco escuro com o botão de agendamento.
9. **Rodapé:** logo, cidade, links de Instagram e WhatsApp.
10. **Botão flutuante:** aparece no celular e some perto da chamada final.

O botão de agendamento aponta para: `https://wa.me/message/VYMDSNJHLQQLI1`

---

## Animações

As animações são suaves e foram pensadas para não cansar. Todas são
desativadas automaticamente para quem usa a opção **reduzir movimento** do sistema.

- **Ao carregar:** título, texto e botões entram em sequência.
- **Ao rolar:** seções e cards surgem com um pequeno deslize (`IntersectionObserver`).
- **No hover:** cards sobem e o ícone gira, a galeria ganha brilho, os botões
  ganham sombra, e o menu tem uma linha que desliza.
- **Cabeçalho:** ganha sombra quando a página é rolada.
- **FAQ:** a seta gira e a resposta abre com deslize.

Para ajustar a intensidade, edite as durações no bloco `/* ===== Animações ===== */`
do CSS.

---

## Rodar localmente

Não precisa de instalação. Basta abrir o arquivo no navegador:

```
# Linux / macOS
xdg-open index.html

# Windows
start index.html
```

Ou, a partir da pasta do projeto, com um servidor simples do Python:

```
python3 -m http.server 8080
```

Depois acesse `http://localhost:8080`.

---

## Rodar com Docker

Build da imagem:

```
docker build -t nataly-site .
```

Execução para teste local:

```
docker run --rm -p 8081:80 nataly-site
```

Acesse `http://localhost:8081`.

---

## Deploy no servidor

A arquitetura prevista é:

```
Internet ──► Cloudflare (DNS)
              │
              ▼
        Servidor (IP público)
              │
              ▼
        Nginx do host (porta 80/443)
          ├── nataly.vgsenterprise.world ──► container nataly-site  (127.0.0.1:8081)
          └── vgsenterprise.world        ──► container do portfolio (127.0.0.1:8080)
```

**1. Subir o container da landing page, escutando só em localhost:**

```
docker run -d --name nataly-site --restart unless-stopped \
  -p 127.0.0.1:8081:80 nataly-site
```

**2. Configurar o Nginx do host** em `/etc/nginx/sites-available/nataly`:

```nginx
server {
    listen 80;
    server_name nataly.vgsenterprise.world;

    location / {
        proxy_pass http://127.0.0.1:8081;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**3. Ativar e recarregar:**

```
sudo ln -s /etc/nginx/sites-available/nataly /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

**Registros DNS (Cloudflare):**

| Tipo | Nome   | Conteúdo         | Proxy     |
|------|--------|------------------|-----------|
| A    | nataly | 51.124.196.174   | DNS only  |

> O proxy fica desligado até o HTTPS estar configurado no servidor.

**Atualizar o site em produção:**

```
docker build -t nataly-site .
docker rm -f nataly-site
docker run -d --name nataly-site --restart unless-stopped \
  -p 127.0.0.1:8081:80 nataly-site
```

---

## Como editar o conteúdo

Tudo fica no `index.html`. Procure pelos comentários e pelas seções:

| O que mudar                 | Onde procurar                              |
|-----------------------------|--------------------------------------------|
| Textos do hero              | `<section>` com `class="hero"`             |
| Texto de "Sobre mim"        | `<section id="sobre">`                     |
| Serviços e itens da lista   | `<section id="servicos">`, cards `.card`   |
| Fotos da galeria            | `<section id="galeria">`, `.galeria-item`  |
| Depoimentos                 | `<section id="depoimentos">`, `.depo`      |
| Perguntas frequentes        | `<section id="duvidas">`, `<details>`      |
| Número/link do WhatsApp     | Procure por `wa.me/message/`               |
| Cores                       | Bloco `:root` no CSS                       |

Para trocar o link do WhatsApp, faça a substituição em todas as ocorrências do
arquivo, incluindo o botão flutuante e o rodapé.

---

## Deploy automático (GitHub Actions)

Cada `push` na branch `main` atualiza o site no servidor. O workflow está em
`.github/workflows/deploy.yml` e roda em um **runner self-hosted** instalado no próprio
servidor, então não usa Docker Hub nem credenciais no GitHub.

Etapas: checkout → `docker compose up -d --build` → verificação em `127.0.0.1:8081` → limpeza de imagens antigas.

Para rodar manualmente: aba **Actions** → **deploy** → **Run workflow**.

## Checklist antes de publicar

- [ ] Substituir os **depoimentos de exemplo** por depoimentos reais, com autorização das clientes.
- [ ] Trocar os **placeholders da galeria** pelas fotos reais de antes e depois.
- [ ] Trocar a **foto principal** (hoje é um gradiente com o monograma "NP").
- [ ] Conferir se os textos de serviços e de FAQ refletem exatamente o que ela oferece.
- [ ] Confirmar o link do WhatsApp abrindo no celular.
- [ ] Testar a responsividade em celular, tablet e desktop.
- [ ] Testar com o modo "reduzir movimento" ativado no sistema.
- [ ] Verificar se o endereço `nataly.vgsenterprise.world` abre com HTTPS.

---

## Próximos passos

1. **HTTPS:** instalar certificado com Certbot (Let's Encrypt) no servidor.
2. **Cloudflare:** em SSL/TLS, usar o modo **Full (strict)** e ligar o proxy (nuvem laranja) nos registros.
3. **Domínio principal e `www`:** definir se `www.vgsenterprise.world` também deve funcionar e incluir no `server_name` do Nginx.
4. **Analytics:** se quiser medir visitas, adicionar uma ferramenta de métricas que respeite a LGPD.
5. **SEO:** adicionar um `sitemap.xml` e um `robots.txt`, e preencher as meta tags com a URL final.

---

## Licença e direitos

© 2026 Nataly Pania. Todos os direitos reservados. Conteúdo, textos, imagens e
identidade visual pertencem à Nataly Pania. Este repositório não deve ser usado
para outros estabelecimentos sem autorização.
