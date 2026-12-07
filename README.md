# Site · Dra. Géssica Carneiro — Estética Avançada

Site institucional da clínica da Dra. Géssica Carneiro (Lagoa Santa – MG), feito para converter pelo WhatsApp e já preparado para tráfego pago.

## Arquivos
| Arquivo | O que é |
|---|---|
| `index.html` | Home (one-page): hero, autoridade, sobre, Endolaser, tratamentos, tecnologia, como funciona, clubes, vale-presente, depoimentos, clínica, FAQ e localização |
| `endolaser.html` | Página do procedimento carro-chefe, que serve de modelo para as demais |
| `MAPA-DE-TAGS.md` | Todos os botões rastreados + passo a passo do GTM, GA4, Pixel da Meta e Google Ads |

HTML/CSS/JS puros, sem build: é só abrir ou hospedar.

## Antes de publicar
- [ ] Confirmar o número do WhatsApp (`whatsapp:` no bloco `GC_CONFIG`, nos dois HTMLs)
- [ ] Trocar `GTM-XXXXXXX` pelo ID do contêiner (2x em cada HTML)
- [ ] Trocar `[PREENCHER-DOMINIO]` pelo domínio final
- [x] Fotos reais da Dra. e da clínica (Drive) + logo oficial
- [ ] Foto para o "mapa do rosto" (seção Tecnologia): um rosto em close, com autorização
- [ ] Preencher COREN, CRBM, formas de pagamento e nº de atendimentos
- [ ] Depoimentos reais, com autorização escrita
- [ ] Revisão dos textos técnicos do Endolaser pela Dra.

## Testar as tags
Abra o site com `?debug_tags=1` no fim da URL e veja os eventos no console (F12).

## Publicar no GitHub Pages
Settings → Pages → Source: *Deploy from a branch* → Branch `main` / `(root)` → Save.
