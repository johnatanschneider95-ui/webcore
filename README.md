# WebCore — Site institucional

Site estático da WebCore (HTML, CSS e JavaScript puros, sem build). Tecnologia que impulsiona negócios.

## Estrutura

```
index.html          página institucional + páginas legais acessadas pelo rodapé
solucoes/dojo/      landing page comercial WebCore Dojo
solucoes/barber/    landing page comercial WebCore Barber
solucoes/commerce/  landing page comercial WebCore Commerce
og-webcore.png      imagem de pré-visualização (Open Graph, 1200x630)
assets/img/         logo, espiral do topo, ícones e imagens dos cards
assets/video/       vídeos dos projetos (Kah Buquês e Tamandaré Burguer)
.nojekyll           necessário para o GitHub Pages servir os arquivos como estão
```

## Publicar no GitHub Pages

1. Crie um repositório vazio no GitHub chamado `webcore`.
2. No terminal, dentro desta pasta:

```bash
git init
git add .
git commit -m "Site WebCore"
git branch -M main
git remote add origin https://github.com/johnatanschneider95-ui/webcore.git
git push -u origin main
```

3. No GitHub: **Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save**.
4. Em alguns minutos o site fica em `https://johnatanschneider95-ui.github.io/webcore/`.

Sem terminal: no repositório, clique em **Add file → Upload files** e arraste todo o conteúdo da pasta (inclusive `assets`).

## Antes de divulgar (pendências)

- [ ] **Dados da empresa:** no fim do `index.html`, preencha o objeto `EMP` (razão social, CNPJ, endereço, e-mail, foro, prazo de reembolso). Enquanto estiver vazio, os campos aparecem em amarelo como "[preencher]" nas páginas legais.
- [ ] **Open Graph:** se usar outro endereço ou domínio, troque `johnatanschneider95-ui.github.io/webcore` nas tags `og:url`, `og:image` e `twitter:image` (no `<head>`).
- [ ] **Google Analytics (opcional):** coloque o ID em `EMP.gaId`. Ele só carrega se o visitante aceitar os cookies.
- [ ] **Autorização dos clientes** (Kah Buquês e Tamandaré Burguer) para exibir os vídeos no portfólio.
- [ ] **Direitos de uso** da logo e das imagens.
- [ ] **Revisão jurídica** da Política de Privacidade, Termos, Cookies e Reembolso (os textos são modelos).
- [ ] **Google Fonts:** o site carrega Inter e Poppins do Google (envia o IP do visitante). O ideal é hospedar as fontes no próprio repositório e atualizar a Política de Privacidade.

## Como editar

- **WhatsApp:** variável `WHATS` no script (somente números, com 55 e DDD).
- **Projetos do carrossel:** cada `<figure class="c">` dentro de `#cam`. Os atributos `data-name`, `data-sub` e `data-url` alimentam o texto e o link abaixo do carrossel.
- **Formulário "Deixe seu contato":** monta uma mensagem pronta e abre o WhatsApp. Nada é gravado no site. Para receber os contatos automaticamente (planilha, CRM, e-mail), é preciso ligar o formulário a um serviço de backend e atualizar a Política de Privacidade.
- **Cores:** azul-marinho `#0F172A`, azul vibrante `#2563EB`, branco `#FFFFFF` e cinza claro `#F8FAFC`.

Todos os direitos reservados © WebCore.

## Soluções comerciais

As três landing pages são servidas pelo próprio site, sem depender de acesso às prévias privadas. A marca e os links no rodapé retornam à seção de soluções. Alterações futuras nas prévias originais precisam ser sincronizadas com suas respectivas pastas neste repositório.
