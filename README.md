# Bendito Burguer - site da hamburgueria

Site estático (HTML, CSS e JavaScript puros), pronto para o **GitHub Pages**. Não precisa de build nem de instalação.

## Estrutura

```
index.html         página inteira (cardápio, carrossel, Instagram, contato)
404.html           página mostrada quando o endereço não existe
assets/            fotos, emblema, favicon e imagem de compartilhamento
robots.txt         libera os buscadores
.nojekyll          faz o GitHub Pages servir os arquivos como estão
CNAME.exemplo      modelo do arquivo CNAME (veja a parte do domínio)
```

## 1. Publicar no GitHub Pages (endereço gratuito)

1. No GitHub, crie um repositório novo (por exemplo `benditoburguer`), público.
2. Envie **todos** os arquivos desta pasta para a raiz do repositório (incluindo a pasta `assets` e o arquivo `.nojekyll`, que é oculto).
3. No repositório, abra **Settings > Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main` e pasta `/ (root)`. Clique em **Save**.
5. Em alguns minutos o site abre em `https://SEU-USUARIO.github.io/benditoburguer/`.

Os caminhos das imagens são relativos, então o site funciona tanto nesse endereço (com o nome do repositório) quanto em um domínio próprio.

## 2. Usar o domínio do cliente

Peça ao proprietário o domínio (por exemplo `benditoburguer.com.br`) e acesso ao painel onde ele foi registrado (Registro.br, GoDaddy, Hostinger etc.).

**Ordem recomendada** (a documentação do GitHub orienta adicionar o domínio no GitHub **antes** de mexer no DNS):

1. No repositório, **Settings > Pages > Custom domain**: digite o domínio (ex.: `www.benditoburguer.com.br`) e salve. O GitHub cria o arquivo `CNAME` sozinho. Se preferir criar à mão, crie um arquivo chamado `CNAME` (sem extensão) na raiz, com apenas o domínio escrito dentro (veja `CNAME.exemplo`).
2. No painel de DNS do domínio, crie os registros abaixo.

**Se o site for em `www.seudominio.com.br` (mais simples):**

| Tipo | Nome | Valor |
|---|---|---|
| CNAME | `www` | `SEU-USUARIO.github.io` |

O valor aponta para `SEU-USUARIO.github.io`, **sem** o nome do repositório.

**Se também quiser abrir em `seudominio.com.br` (sem www):**

| Tipo | Nome | Valor |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |

Opcional, para IPv6 (registros AAAA no nome `@`): `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`.

Com os dois configurados (www e sem www), o GitHub redireciona um para o outro.

3. Aguarde a propagação do DNS, que pode levar até 24 horas.
4. Volte em **Settings > Pages** e marque **Enforce HTTPS** quando a opção ficar disponível (o certificado é gratuito).

Cuidados:
- Apague registros antigos que conflitem (A ou CNAME do mesmo nome apontando para outro lugar).
- Não use registros curinga (`*.seudominio.com.br`).
- Se o domínio estiver no Registro.br, os registros são criados em "Editar zona" (DNS do próprio Registro.br) ou no provedor de DNS que o cliente usar.

## 3. O que editar quando precisar

Tudo fica no `index.html`.

- **Número do WhatsApp:** procure `var WHATS` (formato `55` + DDD + número, sem símbolos). Hoje: `5511914779440`.
- **Cardápio e preços:** procure `var MENU` (nome, descrição, preço `p`, categoria `c`).
- **Adicionais:** procure `var ADD`.
- **Instagram:** procure `instagram.com/benditoburguer00` (aparece no menu, na seção do Instagram e no rodapé).
- **Endereço:** procure `216 Av. Francisco Monteiro` (rodapé).
- **Fotos do carrossel:** procure `var GAL` (lista de arquivos dentro de `assets`). Para trocar uma foto, coloque a nova em `assets` e troque o nome na lista.
- **Foto de um item do cardápio:** procure `var IMG` e as linhas `IMG["Nome do item"]=`.

## 4. Antes de divulgar

- **Imagem de compartilhamento (WhatsApp, Instagram, Facebook):** no `index.html`, a linha `<meta property="og:image" content="assets/og.jpg">` deve ter o endereço completo depois que o domínio estiver ativo, por exemplo `content="https://www.seudominio.com.br/assets/og.jpg"`. Sem isso, algumas redes não mostram a miniatura.
- **Fotos de clientes:** o carrossel mostra clientes de rosto aberto. Confirme com eles que podem aparecer em um site público.
- **Teste os botões de pedido:** clique em "Pedir" em um lanche e confira se o WhatsApp abre no número certo com a mensagem pronta.
- **Fontes:** o site usa a fonte Bebas Neue e Inter, carregadas do Google Fonts. Precisa de internet para aparecerem.
