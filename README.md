# Site · Dra. Géssica Carneiro — Estética Avançada

Site institucional da clínica da Dra. Géssica Carneiro (Lagoa Santa – MG), feito para converter pelo WhatsApp e já preparado para tráfego pago.

## Arquivos
| Arquivo | O que é |
|---|---|
| `index.html` | Home (one-page): hero, autoridade, sobre, Endolaser, tratamentos, tecnologia, como funciona, clubes, vale-presente, depoimentos, clínica, FAQ e localização |
| `endolaser.html`, `botox.html`, `harmonizacao-facial.html`, `preenchimento-labial.html`, `ultrassom-microfocado.html`, `lavieen.html` | Páginas de procedimento (SEO local: "procedimento + Lagoa Santa") |
| `sitemap.xml` / `robots.txt` | Para o Google indexar todas as páginas (enviar o sitemap no Search Console) |
| `MAPA-DE-TAGS.md` | Todos os botões rastreados + passo a passo do GTM, GA4, Pixel da Meta e Google Ads |

HTML/CSS/JS puros, sem build: é só abrir ou hospedar.

## Antes de publicar
- [ ] Confirmar o número do WhatsApp (`whatsapp:` no bloco `GC_CONFIG`, nos dois HTMLs)
- [ ] Trocar `GTM-XXXXXXX` pelo ID do contêiner (2x em cada HTML, em todas as páginas)
- [ ] Se usar domínio próprio: trocar `https://wolfprofissional.github.io/dra-gessica-carneiro/` pelo domínio em todos os HTMLs e no `sitemap.xml`
- [ ] Enviar o `sitemap.xml` no Google Search Console e criar/atualizar o Perfil da Empresa no Google com o link do site
- [x] Fotos reais da Dra. e da clínica (Drive) + logo oficial
- [x] Imagem do "mapa do rosto" (gerada por IA, uso apenas ilustrativo)
- [ ] Incluir nºs do COREN e do CRBM (Sobre e rodapé) e razão social/CNPJ na política de privacidade
- [ ] Depoimentos: seção desativada até haver depoimentos reais autorizados
- [ ] Depoimentos reais, com autorização escrita
- [ ] Revisão dos textos técnicos do Endolaser pela Dra.

## Testar as tags
Abra o site com `?debug_tags=1` no fim da URL e veja os eventos no console (F12).

## Publicar no GitHub Pages
Settings → Pages → Source: *Deploy from a branch* → Branch `main` / `(root)` → Save.
